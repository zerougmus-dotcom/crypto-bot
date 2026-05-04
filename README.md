const TelegramBot = require("node-telegram-bot-api");

const TOKEN = "TON_TOKEN_ICI";
const bot = new TelegramBot(TOKEN, { polling: true });

let vipUsers = [];

function isVIP(id) {
  return vipUsers.includes(id);
}

function addVIP(id) {
  if (!vipUsers.includes(id)) vipUsers.push(id);
}

bot.onText(/\/start/, (msg) => {
  bot.sendMessage(msg.chat.id, "🚀 Bot prêt\nTape /vip");
});

bot.onText(/\/vip/, (msg) => {
  bot.sendMessage(msg.chat.id, "💎 VIP = 10$\nEnvoie /paid TXID");
});

bot.onText(/\/paid (.+)/, (msg) => {
  addVIP(msg.from.id);
  bot.sendMessage(msg.chat.id, "✅ VIP activé !");
});

bot.onText(/\/signal/, (msg) => {
  if (!isVIP(msg.from.id)) {
    return bot.sendMessage(msg.chat.id, "⛔ VIP requis");
  }

  bot.sendMessage(msg.chat.id, "🚨 SIGNAL VIP\nTP1: +3%");
});
