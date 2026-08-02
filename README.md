# -ViralgramBot
    Professional Telegram AI Bot
from telegram import Update, ReplyKeyboardMarkup
from telegram.ext import Application, CommandHandler, MessageHandler, filters, ContextTypes

TOKEN = "BU_YERGA_YANGI_BOT_TOKENINGIZ"

keyboard = ReplyKeyboardMarkup(
    [["⭐ Premium sotib olish"], ["📞 Admin"]],
    resize_keyboard=True
)

async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    await update.message.reply_text(
        "Assalomu alaykum!\n\nPremium UZ botiga xush kelibsiz.",
        reply_markup=keyboard
    )

async def menu(update: Update, context: ContextTypes.DEFAULT_TYPE):
    text = update.message.text

    if text == "⭐ Premium sotib olish":
        await update.message.reply_text(
            "Username'ingizni yuboring.\n\nMasalan: @username"
        )

    elif text == "📞 Admin":
        await update.message.reply_text(
            "@Premiumuzb_bot"
        )

def main():
    app = Application.builder().token(TOKEN).build()

    app.add_handler(CommandHandler("start", start))
    app.add_handler(MessageHandler(filters.TEXT & ~filters.COMMAND, menu))

    print("Bot ishga tushdi...")
    app.run_polling()

if __name__ == "__main__":
    main()
