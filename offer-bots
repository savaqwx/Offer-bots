
import os
import time
import re
import requests

TOKEN = os.environ["BOT_TOKEN"]
OWNER_ID = int(os.environ["OWNER_ID"])
API = f"https://api.telegram.org/bot{TOKEN}/"

def call(method, data):
    r = requests.post(API + method, json=data, timeout=40)
    return r.json()

def send_offer(chat_id, connection_id, url, price, lang):
    gift = url.split("/")[-1]

    if lang == "en":
        title = "NFT PURCHASE OFFER"
        buyer = "Buyer"
        price_text = "Offer price"
        expiry = "Expires in 24 hours"
        accept = "Accept"
        reject = "Decline"
    else:
        title = "ПРЕДЛОЖЕНИЕ ПОКУПКИ NFT"
        buyer = "Покупатель"
        price_text = "Цена предложения"
        expiry = "Действует 24 часа"
        accept = "Принять"
        reject = "Отклонить"

    text = (
        f"🎁 {title}\n\n"
        f"NFT: {gift}\n"
        f"🔗 {url}\n\n"
        f"👤 {buyer}: покупатель\n"
        f"⭐ {price_text}: {price}\n\n"
        f"⏳ {expiry}"
    )

    keyboard = {
        "inline_keyboard": [[
            {"text": f"✅ {accept}", "callback_data": "accept"},
            {"text": f"❌ {reject}", "callback_data": "reject"}
        ]]
    }

    return call("sendMessage", {
        "chat_id": chat_id,
        "business_connection_id": connection_id,
        "text": text,
        "reply_markup": keyboard
    })

def edit_offer(chat_id, message_id, connection_id, text, keyboard):
    return call("editMessageText", {
        "chat_id": chat_id,
        "message_id": message_id,
        "business_connection_id": connection_id,
        "text": text,
        "reply_markup": keyboard
    })

def answer_callback(callback_id, text):
    call("answerCallbackQuery", {
        "callback_query_id": callback_id,
        "text": text
    })

def main():
    offset = 0
    print("NFT Offer System started")

    while True:
        try:
            updates = call("getUpdates", {
                "offset": offset,
                "timeout": 30,
                "allowed_updates": [
                    "business_message",
                    "callback_query"
                ]
            })

            for update in updates.get("result", []):
                offset = update["update_id"] + 1

                # Команда покупателя
                msg = update.get("business_message")

                if msg:
                    if msg.get("from", {}).get("id") != OWNER_ID:
                        continue

                    connection = msg.get("business_connection_id")
                    chat_id = msg["chat"]["id"]
                    command = msg.get("text", "")

                    match = re.match(
                        r"^/плм(?:@\w+)?\s+(https://t\.me/nft/\S+)"
                        r"\s+(\d+)\s+(ru|en)$",
                        command.strip(),
                        re.I
                    )

                    if match and connection:
                        url, price, lang = match.groups()
                        price = int(price)

                        if not 1 <= price <= 100000:
                            continue

                        send_offer(
                            chat_id,
                            connection,
                            url,
                            price,
                            lang.lower()
                        )

                # Кнопки предложения
                query = update.get("callback_query")

                if query:
                    data = query.get("data")
                    user_id = query["from"]["id"]
                    message = query.get("message", {})

                    if not message.get("business_connection_id"):
                        continue

                    chat_id = message["chat"]["id"]
                    message_id = message["message_id"]
                    connection = message["business_connection_id"]

                    if data == "accept" and user_id != OWNER_ID:
                        answer_callback(query["id"], "Предложение принято")

                        edit_offer(
                            chat_id, message_id, connection,
                            message.get("text", "") +
                            "\n\n✅ Продавец принял предложение.",
                            {"inline_keyboard": [[
                                {
                                    "text": "🎁 Передать подарок",
                                    "callback_data": "transfer"
                                }
                            ]]}
                        )

                    elif data == "reject" and user_id != OWNER_ID:
                        answer_callback(query["id"], "Предложение отклонено")
                        edit_offer(
                            chat_id, message_id, connection,
                            message.get("text", "") +
                            "\n\n❌ Предложение отклонено.",
                            {"inline_keyboard": []}
                        )

                    elif data == "transfer" and user_id != OWNER_ID:
                        answer_callback(query["id"], "Ожидается передача NFT")

                        edit_offer(
                            chat_id, message_id, connection,
                            message.get("text", "") +
                            "\n\n🎁 Продавец подтвердил готовность передать NFT."
                            "\n\nОткройте профиль покупателя и выполните "
                            "передачу подарка штатными средствами Telegram."
                            "\n\nПосле фактического получения покупатель "
                            "может подтвердить получение.",
                            {"inline_keyboard": [[
                                {
                                    "text": "✅ Подтвердить получение",
                                    "callback_data": "received"
                                }
                            ]]}
                        )

                    elif data == "received" and user_id == OWNER_ID:
                        answer_callback(query["id"], "Получение подтверждено")
                        edit_offer(
                            chat_id, message_id, connection,
                            message.get("text", "") +
                            "\n\n✅ Покупатель подтвердил получение NFT."
                            "\n💰 Ожидается ручная оплата продавцу.",
                            {"inline_keyboard": []}
                        )

        except Exception as error:
            print("Error:", error)
            time.sleep(3)

if __name__ == "__main__":
    main()
