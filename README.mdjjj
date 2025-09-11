import os
import openai
from telegram import Update, InlineKeyboardButton, InlineKeyboardMarkup
from telegram.ext import ApplicationBuilder, CommandHandler, ContextTypes

# Secrets থেকে নেওয়া
openai.api_key = os.getenv("OPENAI_API_KEY")      # Replit Secrets এ বসান
bot_token = os.getenv("TELEGRAM_BOT_TOKEN")      # Replit Secrets এ বসান

# ইউজারদের coin ট্র্যাক করার জন্য ডিকশনারি
user_coins = {}

# /start কমান্ড
async def start(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.effective_user.id
    if user_id not in user_coins:
        user_coins[user_id] = 0
    await update.message.reply_text(
        f"হ্যালো {update.effective_user.first_name}! আপনার coin balance: {user_coins[user_id]}"
    )

# /tap কমান্ড - coin যোগ করা
async def tap(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.effective_user.id
    user_coins[user_id] = user_coins.get(user_id, 0) + 1
    await update.message.reply_text(f"আপনি একটি coin পেয়েছেন! মোট coin: {user_coins[user_id]}")

# /coins কমান্ড - coin balance দেখানো
async def coins(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_id = update.effective_user.id
    balance = user_coins.get(user_id, 0)
    await update.message.reply_text(f"আপনার coin balance: {balance}")

# /ask কমান্ড - OpenAI থেকে উত্তর
async def ask_ai(update: Update, context: ContextTypes.DEFAULT_TYPE):
    user_msg = " ".join(context.args)
    if not user_msg:
        await update.message.reply_text("প্রশ্ন লিখুন। উদাহরণ: /ask আপনার প্রশ্ন")
        return

    response = openai.ChatCompletion.create(
        model="gpt-4",
        messages=[
            {"role": "system", "content": "You are a helpful assistant."},
            {"role": "user", "content": user_msg}
        ]
    )
    answer = response['choices'][0]['message']['content']
    await update.message.reply_text(answer)

# /play কমান্ড - Game URL button
async def play_game(update: Update, context: ContextTypes.DEFAULT_TYPE):
    game_url = "https://your-hosted-game-url.com"  # আপনার হোস্ট করা game URL
    keyboard = [[InlineKeyboardButton("Play Game", url=game_url)]]
    reply_markup = InlineKeyboardMarkup(keyboard)
    await update.message.reply_text("Click the button to play:", reply_markup=reply_markup)

# App setup
app = ApplicationBuilder().token(bot_token).build()
app.add_handler(CommandHandler("start", start))
app.add_handler(CommandHandler("tap", tap))
app.add_handler(CommandHandler("coins", coins))
app.add_handler(CommandHandler("ask", ask_ai))
app.add_handler(CommandHandler("play", play_game))

# Bot run
app.run_polling()# Tapio
Tapio
