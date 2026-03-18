# adrian-bot
Telegram bot by

import telebot

# حط التوكن مالك هنا
TOKEN = "8602323800:AAHEN6zZzHxh1caNXmY2v6Jv-GsVFrQpe04"

bot = telebot.TeleBot(TOKEN)

# أمر /start
@bot.message_handler(commands=['start'])
def start(message):
    bot.reply_to(message, "هلا بيك بك بوت أدريان 😎🔥")

# يرد على أي رسالة بنص المستخدم
@bot.message_handler(func=lambda msg: True)
def echo(message):
    bot.reply_to(message, "انت كتبت: " + message.text)

# يخلي البوت يشتغل بدون توقف
bot.infinity_polling()