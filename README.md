"""
ربات گپ جو - چت ناشناس تصادفی روی تلگرام
نسخه‌ی اولیه (MVP) - فقط متن، انتخاب جنسیت، جفت‌سازی بر اساس ترجیح، گزارش/بلاک
"""

import logging
import os
import random
from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup
from telegram.ext import (
    Application,
    CommandHandler,
    MessageHandler,
    CallbackQueryHandler,
    ContextTypes,
    filters,
)

logging.basicConfig(
    format="%(asctime)s - %(name)s - %(levelname)s - %(message)s",
    level=logging.INFO,
)
logger = logging.getLogger(__name__)

# ---------------------------------------------------------------------------
# داده‌های درون‌حافظه‌ای (In-memory data)
# نکته: با ری‌استارت شدن سرور این اطلاعات پاک می‌شن. برای شروع کافیه،
# اگه بعداً خواستی دائمی بشه باید دیتابیس (مثل SQLite یا Postgres) اضافه کنیم.
# ---------------------------------------------------------------------------

GENDER_MALE = "male"
GENDER_FEMALE = "female"

PREF_MALE = "pref_male"
PREF_FEMALE = "pref_female"
PREF_ANY = "pref_any"

# user_id -> {"gender": str, "preference": str}
user_profiles: dict[int, dict] = {}

# صف انتظار کاربرانی که دنبال جفت هستن: لیستی از user_id
waiting_queue: list[int] = []

# چت‌های فعال: user_id -> partner_user_id
active_chats: dict[int, int] = {}

# کاربرانی که هم رو بلاک کردن: user_id -> set(user_id)
blocked_pairs: dict[int, set] = {}


def is_compatible(user_a: int, user_b: int) -> bool:
    """بررسی می‌کنه دو کاربر بر اساس ترجیح جنسیتی و بلاک‌لیست می‌تونن جفت بشن یا نه."""
    if user_b in blocked_pairs.get(user_a, set()):
        return False
    if user_a in blocked_pairs.get(user_b, set()):
        return False

    profile_a = user_profiles.get(user_a)
    profile_b = user_profiles.get(user_b)
    if not profile_a or not profile_b:
        return False

    pref_a = profile_a["preference"]
    pref_b = profile_b["preference"]
    gender_a = profile_a["gender"]
    gender_b = profile_b["gender"]

    a_ok = (
        pref_a == PREF_ANY
        or (pref_a == PREF_MALE and gender_b == GENDER_MALE)
        or (pref_a == PREF_FEMALE and gender_b == GENDER_FEMALE)
    )
    b_ok = (
        pref_b == PREF_ANY
        or (pref_b == PREF_MALE and gender_a == GENDER_MALE)
        or (pref_b == PREF_FEMALE and gender_a == GENDER_FEMALE)
    )
    return a_ok and b_ok


async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.effective_user.id

    if user_id in active_chats:
        await update.message.reply_text(
            "شما الان توی یه گفتگو هستید. برای پایان دادن /stop رو بزنید."
        )
        return

    if user_id in user_profiles:
        # کاربر قبلاً پروفایل ساخته، مستقیم بره صف انتظار
        await enter_queue(update, context, user_id)
        return

    keyboard = [
        [
            InlineKeyboardButton("👦 مذکر", callback_data=f"gender_{GENDER_MALE}"),
            InlineKeyboardButton("👧 مؤنث", callback_data=f"gender_{GENDER_FEMALE}"),
        ]
    ]
    await update.message.reply_text(
        "به گپ جو خوش اومدی! 👋\nاول جنسیت خودت رو انتخاب کن:",
        reply_markup=InlineKeyboardMarkup(keyboard),
    )


async def gender_chosen(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()
    user_id = query.from_user.id
    gender = query.data.split("_", 1)[1]

    user_profiles[user_id] = {"gender": gender, "preference": None}

    keyboard = [
        [InlineKeyboardButton("👦 فقط مذکر", callback_data=f"pref_{PREF_MALE}")],
        [InlineKeyboardButton("👧 فقط مؤنث", callback_data=f"pref_{PREF_FEMALE}")],
        [InlineKeyboardButton("🤷 فرقی نداره", callback_data=f"pref_{PREF_ANY}")],
    ]
    await query.edit_message_text(
        "حالا بگو دنبال چه کسی می‌گردی:",
        reply_markup=InlineKeyboardMarkup(keyboard),
    )


async def preference_chosen(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()
    user_id = query.from_user.id
    # callback_data شکلش هست مثلا "pref_pref_male" (چون PREF_MALE خودش با pref_ شروع میشه)
    # فقط اولین "pref_" رو حذف می‌کنیم تا برسیم به مقدار واقعی مثل "pref_male"
    preference = query.data.replace("pref_", "", 1)

    user_profiles[user_id]["preference"] = preference

    await query.edit_message_text("پروفایلت ثبت شد ✅ حالا دنبال یه نفر برات می‌گردم...")
    await try_match(user_id, context)


async def enter_queue(update: Update, context: ContextTypes.DEFAULT_TYPE, user_id: int):
    await update.message.reply_text("دارم دنبال یه نفر برات می‌گردم... 🔎")
    await try_match(user_id, context)


async def try_match(user_id: int, context: ContextTypes.DEFAULT_TYPE):
    # دنبال یه کاربر سازگار توی صف بگرد
    for other_id in waiting_queue:
        if other_id == user_id:
            continue
        if is_compatible(user_id, other_id):
            waiting_queue.remove(other_id)
            active_chats[user_id] = other_id
            active_chats[other_id] = user_id

            await context.bot.send_message(
                user_id, "یه نفر پیدا شد! 🎉 می‌تونید ناشناس چت کنید.\n/next برای رفتن سراغ نفر بعدی\n/stop برای پایان"
            )
            await context.bot.send_message(
                other_id, "یه نفر پیدا شد! 🎉 می‌تونید ناشناس چت کنید.\n/next برای رفتن سراغ نفر بعدی\n/stop برای پایان"
            )
            return

    # کسی پیدا نشد، بره توی صف انتظار
    if user_id not in waiting_queue:
        waiting_queue.append(user_id)


async def relay_message(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.effective_user.id

    if user_id not in active_chats:
        await update.message.reply_text(
            "شما الان توی گفتگو نیستید. برای شروع /start رو بزنید."
        )
        return

    partner_id = active_chats[user_id]
    await context.bot.send_message(partner_id, update.message.text)


async def next_chat(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.effective_user.id
    await end_chat_internal(user_id, context, notify_partner=True)
    await update.message.reply_text("رفتی سراغ نفر بعدی... 🔎")
    await try_match(user_id, context)


async def stop_chat(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.effective_user.id
    if user_id in waiting_queue:
        waiting_queue.remove(user_id)
    ended = await end_chat_internal(user_id, context, notify_partner=True)
    if ended:
        await update.message.reply_text("گفتگو تموم شد. برای شروع دوباره /start رو بزن.")
    else:
        await update.message.reply_text("شما توی گفتگویی نیستید.")


async def report_user(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.effective_user.id
    if user_id not in active_chats:
        await update.message.reply_text("الان توی گفتگویی نیستید که بخواید گزارش بدید.")
        return

    partner_id = active_chats[user_id]
    blocked_pairs.setdefault(user_id, set()).add(partner_id)

    await end_chat_internal(user_id, context, notify_partner=True, report=True)
    await update.message.reply_text(
        "این کاربر گزارش و بلاک شد؛ دیگه هیچ‌وقت باهاش جفت نمی‌شید. 🚫"
    )
    await try_match(user_id, context)


async def end_chat_internal(user_id: int, context: ContextTypes.DEFAULT_TYPE, notify_partner=False, report=False) -> bool:
    if user_id not in active_chats:
        return False

    partner_id = active_chats.pop(user_id)
    active_chats.pop(partner_id, None)

    if notify_partner:
        msg = "طرف مقابل گفتگو رو ترک کرد." if not report else "طرف مقابل گزارشتون داد و گفتگو تموم شد."
        try:
            await context.bot.send_message(partner_id, msg + "\nبرای شروع دوباره /start رو بزنید.")
        except Exception:
            pass

    return True


def main():
    token = os.environ.get("BOT_TOKEN")
    if not token:
        raise RuntimeError("متغیر محیطی BOT_TOKEN تنظیم نشده")

    app = Application.builder().token(token).build()

    app.add_handler(CommandHandler("start", start))
    app.add_handler(CommandHandler("next", next_chat))
    app.add_handler(CommandHandler("stop", stop_chat))
    app.add_handler(CommandHandler("report", report_user))
    app.add_handler(CallbackQueryHandler(gender_chosen, pattern=r"^gender_"))
    app.add_handler(CallbackQueryHandler(preference_chosen, pattern=r"^pref_"))
    app.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, relay_message))

    logger.info("ربات گپ جو داره اجرا می‌شه...")
    app.run_polling()


if __name__ == "__main__":
    main()
