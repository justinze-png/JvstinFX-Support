import os
import asyncio
from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup
from telegram.ext import (
    Application,
    CommandHandler,
    CallbackQueryHandler,
    MessageHandler,
    ContextTypes,
    filters,
)

TOKEN = os.getenv("8761927135:AAF00hMvj9x8LkN9EmYkYg6mbD9akAMSXlw")
ADMIN_ID = 8686700141  # <- DEINE TELEGRAM ID

user_lang = {}

# ---------------- MAIN MENU ----------------
async def show_menu(chat_id, context):
    keyboard = [
        [InlineKeyboardButton("📘 Start Guide", callback_data="guide")],
        [InlineKeyboardButton("💬 Support", callback_data="support")],
        [InlineKeyboardButton("🌍 Language", callback_data="lang")],
    ]

    await context.bot.send_message(
        chat_id,
        "👋 Welcome! Please choose an option:",
        reply_markup=InlineKeyboardMarkup(keyboard)
    )


# ---------------- START ----------------
async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await show_menu(update.effective_chat.id, context)


# ---------------- MENU HANDLER ----------------
async def menu_handler(update: Update, context: ContextTypes.DEFAULT_TYPE):
    query = update.callback_query
    await query.answer()

    data = query.data
    chat_id = query.message.chat_id

    # BACK TO MENU
    if data == "menu":
        await show_menu(chat_id, context)
        return

    # GUIDE
    if data == "guide":
        keyboard = [[InlineKeyboardButton("⬅️ Back", callback_data="menu")]]

        await query.edit_message_text(
            "📘 START GUIDE\n\nPress start guide to begin setup.",
            reply_markup=InlineKeyboardMarkup(keyboard)
        )

    # SUPPORT
    elif data == "support":
        keyboard = [[InlineKeyboardButton("⬅️ Back", callback_data="menu")]]

        await query.edit_message_text(
            "💬 Send me your message here in chat.",
            reply_markup=InlineKeyboardMarkup(keyboard)
        )

    # LANGUAGE MENU
    elif data == "lang":
        keyboard = [
            [
                InlineKeyboardButton("🇩🇪 Deutsch", callback_data="de"),
                InlineKeyboardButton("🇬🇧 English", callback_data="en"),
            ],
            [InlineKeyboardButton("⬅️ Back", callback_data="menu")]
        ]

        await query.edit_message_text(
            "🌍 What language do you speak?",
            reply_markup=InlineKeyboardMarkup(keyboard)
        )

    # ---------------- DE FLOW ----------------
    elif data == "de":
        await query.edit_message_text("🇩🇪 Deutsch ausgewählt")

        async def flow():
            chat_id = query.message.chat_id

            # 0 MIN
            await context.bot.send_message(chat_id,
"""🚀 JVSTIN FX VIP – Registrierungsanleitung

1️⃣ Broker Konto:
https://vigco.co/la-com-inv/of449Lyk

➡️ MT5 Standard Konto erstellen

2️⃣ Bonus aktivieren (150%)

3️⃣ Mindestens 50€ einzahlen

4️⃣ UID + Name senden

VIP Zugang folgt ⭐️
""")

            # 2 MIN
            await asyncio.sleep(120)
            await context.bot.send_message(chat_id,
"💬 Wenn du Hilfe brauchst, frag einfach jederzeit nach 👍")

            # 5 MIN
            await asyncio.sleep(180)
            await context.bot.send_message(chat_id,
"""📩 Wenn du schon einen Account hast:

Sende E-Mail an:
Garrett.Chilvers@vantagemarkets.com

Betreff: IB Change

Text:
Move my account to 24006718

Danach mit ✅ antworten
""")

        asyncio.create_task(flow())

    # ---------------- EN FLOW ----------------
    elif data == "en":
        await query.edit_message_text("🇬🇧 English selected")

        async def flow():
            chat_id = query.message.chat_id

            await context.bot.send_message(chat_id,
"""🚀 JVSTIN FX VIP – Registration Guide

1️⃣ Create broker account:
https://vigco.co/la-com-inv/of449Lyk

2️⃣ Activate 150% bonus

3️⃣ Deposit minimum 50€

4️⃣ Send UID + name

VIP access follows ⭐️
""")

            await asyncio.sleep(120)
            await context.bot.send_message(chat_id,
"💬 If you need help, just ask anytime 👍")

            await asyncio.sleep(180)
            await context.bot.send_message(chat_id,
"""📩 If you already have an account:

Send email to:
Garrett.Chilvers@vantagemarkets.com

Subject: IB Change

Text:
Move my account to 24006718

Then reply with ✅
""")

        asyncio.create_task(flow())


# ---------------- SUPPORT SYSTEM ----------------
async def forward_to_admin(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user = update.effective_user

    await context.bot.send_message(
        ADMIN_ID,
        f"📩 NEW MESSAGE\n\n"
        f"Name: {user.first_name}\n"
        f"ID: {user.id}\n\n"
        f"{update.message.text}"
    )


# ---------------- ADMIN REPLY ----------------
async def reply(update: Update, context: ContextTypes.DEFAULT_TYPE):
    if update.effective_user.id != ADMIN_ID:
        return

    user_id = int(context.args[0])
    msg = " ".join(context.args[1:])

    await context.bot.send_message(user_id, msg)


# ---------------- SETUP ----------------
app = Application.builder().token(TOKEN).build()

app.add_handler(CommandHandler("start", start))
app.add_handler(CallbackQueryHandler(menu_handler))
app.add_handler(CommandHandler("reply", reply))
app.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, forward_to_admin))

print("Bot läuft...")
app.run_polling()
