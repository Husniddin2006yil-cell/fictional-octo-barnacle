{
  "name": "vpn-bot",
  "version": "1.0.0",
  "main": "index.js",
  "scripts": {
    "start": "node index.js"
  },
  "dependencies": {
    "express": "^4.18.2",
    "body-parser": "^1.20.2",
    "node-telegram-bot-api": "^0.61.0"
  }
}
const express = require("express");
const bodyParser = require("body-parser");
const TelegramBot = require("node-telegram-bot-api");
const path = require("path");

const token = "8555630882:AAG4stfUf6hpDxwKQL7jteQYmomC4Xpql44";
const bot = new TelegramBot(token);

// Webhook URL
bot.setWebHook(`${process.env.VERCEL_URL}/bot${token}`);

const app = express();
app.use(bodyParser.json());
app.use(express.static(path.join(__dirname,"public")));

// Webhook endpoint
app.post(`/bot${token}`, (req,res)=>{
  bot.processUpdate(req.body);
  res.sendStatus(200);
});

// Invoice data
const invoiceData = {
  "1month": {title:"VPN 1 oy", description:"TurboNet VPN 1 oy", payload:"vpn_1month", currency:"XTR", prices:[{label:"1 oy", amount:75}]},
  "3months": {title:"VPN 3 oy", description:"TurboNet VPN 3 oy", payload:"vpn_3months", currency:"XTR", prices:[{label:"3 oy", amount:200}]},
  "6months": {title:"VPN 6 oy", description:"TurboNet VPN 6 oy", payload:"vpn_6months", currency:"XTR", prices:[{label:"6 oy", amount:350}]}
};

// Invoice link endpoint
app.get("/invoice/:plan", async (req,res)=>{
  const plan = req.params.plan;
  if(invoiceData[plan]){
    const link = await bot.createInvoiceLink(invoiceData[plan]);
    res.json({link});
  } else res.status(404).send("Plan topilmadi");
});

// /start
bot.onText(/\/start/, msg=>{
  bot.sendMessage(msg.chat.id,"🚀 TurboNet VPN bot ishga tushdi! Tanlang va Stars orqali to‘lang.");
});

// Successful payment
bot.on("successful_payment", msg=>{
  bot.sendMessage(msg.chat.id,"✅ To‘lov qabul qilindi. VPN aktiv!");
});

app.listen(3000,()=>console.log("Server ishlayapti"));
function buy(plan){
    fetch(`/invoice/${plan}`)
      .then(res=>res.json())
      .then(data=>{
         Telegram.WebApp.openInvoice({slug: data.link.split('/').pop()});
      })
      .catch(()=>Telegram.WebApp.showAlert("❌ Xatolik, keyinroq urinib ko‘ring"));
}
