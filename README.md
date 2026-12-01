
import os
import sqlite3
from datetime import datetime, timedelta

from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup
from telegram.ext import (
    Application, CommandHandler, MessageHandler,
    CallbackQueryHandler, ContextTypes, filters
)

TOKEN = os.getenv("8870932846:AAFBu0O-vvDapRRbjhPvMX7h1Ac0Y4H5MfU")
ADMIN_ID = 8437936455 int(os.getenv("ADMIN_ID",8437936455 "0"))
CHANNEL = os.getenv("CHANNEL_USERNAME", "").replace("@", "")

db = sqlite3.connect("anime.db", check_same_thread=False)
db.execute("""CREATE TABLE IF NOT EXISTS users (
    id INTEGER PRIMARY KEY, expires TEXT)""")
db.execute("""CREATE TABLE IF NOT EXISTS anime (
    code TEXT PRIMARY KEY, name TEXT, video TEXT)""")
db.commit()


def is_admin(user_id):
    return user_id == ADMIN_ID and ADMIN_ID != 8437936455


def main_menu():
    return InlineKeyboardMarkup([
        [InlineKeyboardButton("🔎 Anime qidirish", callback_data="search")],
        [InlineKeyboardButton("👤 Obunam", callback_data="status")]
    ])


def admin_menu():
    return InlineKeyboardMarkup([
        [InlineKeyboardButton("➕ Anime qo‘shish", callback_data="add")],
        [InlineKeyboardButton("📚 Anime ro‘yxati", callback_data="list")],
        [InlineKeyboardButton("🗑 Anime o‘chirish", callback_data="delete")],
        [InlineKeyboardButton("📊 Statistika", callback_data="stats")]
    ])


async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    uid = update.effective_user.id
    row = db.execute("SELECT expires FROM users WHERE id=?", (uid,)).fetchone()

    if not row:
        expiry = datetime.now() + timedelta(days=30)
        db.execute("INSERT INTO users VALUES (?,?)",
                   (uid, expiry.isoformat()))
        db.commit()

    if is_admin(uid):
        await update.message.reply_text(
            "🎌 KUROZEN.UZ ADMIN PANEL",
            reply_markup=admin_menu()
        )
    else:
        await update.message.reply_text(
            "🎌 KUROZEN.UZ anime botiga xush kelibsiz!\n"
            "Anime kodini yuboring.",
            reply_markup=main_menu()
        )


async def buttons(update: Update, context: ContextTypes.DEFAULT_TYPE):
    q = update.callback_query
    await q.answer()
    uid = q.from_user.id
    action = q.data

    if action == "status":
        row = db.execute("SELECT expires FROM users WHERE id=?",
                         (uid,)).fetchone()
        if row:
            await q.message.reply_text("Obuna muddati: " + row[0][:10])
        else:
            await q.message.reply_text("Obuna topilmadi.")
        return

    if action == "search":
        await q.message.reply_text("Anime kodini yuboring:")
        return

    if not is_admin(uid):
        return

    if action == "add":
        context.user_data["step"] = "code"
        await q.message.reply_text("Yangi anime kodini yuboring:")
    elif action == "delete":
        context.user_data["step"] = "delete"
        await q.message.reply_text("O‘chiriladigan anime kodini yuboring:")
    elif action == "list":
        rows = db.execute("SELECT code,name FROM anime").fetchall()
        msg = "\n".join(f"{c} — {n}" for c, n in rows)
        await q.message.reply_text(msg or "Anime hali qo‘shilmagan.")
    elif action == "stats":
        users = db.execute("SELECT COUNT(*) FROM users").fetchone()[0]
        animes = db.execute("SELECT COUNT(*) FROM anime").fetchone()[0]
        await q.message.reply_text(
            f"📊 Statistika\nFoydalanuvchilar: {users}\nAnimelar: {animes}"
        )


async def messages(update: Update, context: ContextTypes.DEFAULT_TYPE):
    uid = update.effective_user.id
    step = context.user_data.get("step")

    if is_admin(uid) and step:
        if step == "code":
            context.user_data["anime_code"] = update.message.text.strip()
            context.user_data["step"] = "name"
            await update.message.reply_text("Anime nomini yuboring:")
            return

        if step == "name":
            context.user_data["anime_name"] = update.message.text.strip()
            context.user_data["step"] = "video"
            await update.message.reply_text(
                "Endi anime videosini botga yuboring:"
            )
            return

        if step == "video":
            if not update.message.video:
                await update.message.reply_text("Iltimos, video yuboring.")
                return
            code = context.user_data["anime_code"]
            name = context.user_data["anime_name"]
            file_id = update.message.video.file_id
            db.execute("INSERT OR REPLACE INTO anime VALUES (?,?,?)",
                       (code, name, file_id))
            db.commit()
            context.user_data.clear()
            await update.message.reply_text(
                f"✅ Anime saqlandi!\n{name}\nKod: {code}",
                reply_markup=admin_menu()
            )
            return

        if step == "delete":
            code = update.message.text.strip()
            db.execute("DELETE FROM anime WHERE code=?", (code,))
            db.commit()
            context.user_data.clear()
            await update.message.reply_text(
                "Anime o‘chirildi.", reply_markup=admin_menu()
            )
            return

    code = update.message.text.strip()
    row = db.execute("SELECT name,video FROM anime WHERE code=?",
                     (code,)).fetchone()

    if row:
        await update.message.reply_text("🎌 " + row[0])
        await context.bot.send_video(
            chat_id=uid, video=row[1], caption=row[0]
        )
    else:
        await update.message.reply_text(
            "Bu kod bo‘yicha anime topilmadi. Kodni tekshiring."
        )


async def grant(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if not is_admin(update.effective_user.id):
        return
    if len(context.args) != 2:
        await update.message.reply_text("/grant USER_ID KUN")
        return
    try:
        uid = int(context.args[0])
        days = int(context.args[1])
        expiry = datetime.now() + timedelta(days=days)
        db.execute("INSERT OR REPLACE INTO users VALUES (?,?)",
                   (uid, expiry.isoformat()))
        db.commit()
        await update.message.reply_text("✅ Obuna muddati berildi.")
    except ValueError:
        await update.message.reply_text("Raqamlarni to‘g‘ri kiriting.")


def main():
    if not TOKEN:
        raise RuntimeError("TELEGRAM_BOT_TOKEN kiritilmagan")

    app = Application.builder().token(TOKEN).build()
    app.add_handler(CommandHandler("start", start))
    app.add_handler(CommandHandler("grant", grant))
    app.add_handler(CallbackQueryHandler(buttons))
    app.add_handler(MessageHandler(
        filters.TEXT & ~filters.COMMAND, messages
    ))
    app.add_handler(MessageHandler(filters.VIDEO, messages))
    app.run_polling()


if __name__ == "__main__":
    main()

