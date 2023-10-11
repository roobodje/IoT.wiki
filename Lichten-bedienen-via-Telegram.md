# Introduction
Welcome to this manual. This manual provides a step-by-step process for using an ESP8266 microcontroller to send messages to Telegram. You will learn how to create a Telegram bot, configure the necessary hardware and software, write code, and connect your ESP8266 to Telegram to send messages.

# Requirements
* An ESP8266 development board (e.g., NodeMCU or Wemos D1 Mini).
![Untitled](https://github.com/roobodje/IoT/assets/118179204/8a4ccb67-3ce4-4639-aaf3-cf32c37f0318)

* A computer with the Arduino IDE installed. (https://www.arduino.cc/en/software)
* Access to a Wi-Fi network.
* Telegram (https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=&cad=rja&uact=8&ved=2ahUKEwiW_qik5u2BAxUI4AIHHZgZBC0QFnoECA0QAQ&url=https%3A%2F%2Fdesktop.telegram.org%2F&usg=AOvVaw0_WYDj_UdUxVr2jbV9Msfh&opi=89978449)

# Step 1: setting up the chatbot
* Open the Telegram app on your mobile device.
* Search for "BotFather" and start a chat with this bot.
* Use the command /newbot to create a new bot.
* Follow the instructions to set a name and username for your bot.
* After creating the bot, you will receive an API token. Keep this token secure, as you'll need it later.

# Step 2: Arduino integration
* Install the Arduino IDE on your computer if you haven't already.
* Add ESP8266 board support to the Arduino IDE:
* Open the Arduino IDE.
* Go to "File" -> "Preferences."
* Add the following URL to the "Additional Boards Manager URLs" field: http://arduino.esp8266.com/stable/package_esp8266com_index.json
* Go to "Tools" -> "Board" -> "Boards Manager" and search for "esp8266" to install the appropriate board support.
* Install the following libraries via the Arduino Library Manager (Go to "Sketch" -> "Include Library"):
* "Adafruit MQTT" by Adafruit
* "ArduinoJSON" by Benoit Blanchon

# Step 3: adding the code
* Create a new Arduino sketch and add the following code.
`/*
  Rui Santos
  Complete project details at https://RandomNerdTutorials.com/telegram-control-esp32-esp8266-nodemcu-outputs/

  Project created using Brian Lough's Universal Telegram Bot Library: https://github.com/witnessmenow/Universal-Arduino-Telegram-Bot
  Example based on the Universal Arduino Telegram Bot Library: https://github.com/witnessmenow/Universal-Arduino-Telegram-Bot/blob/master/examples/ESP8266/FlashLED/FlashLED.ino
*/

#ifdef ESP32#include <WiFi.h>#else#include <ESP8266WiFi.h>#endif#include <WiFiClientSecure.h>#include <UniversalTelegramBot.h>   // Universal Telegram Bot Library written by Brian Lough: https://github.com/witnessmenow/Universal-Arduino-Telegram-Bot#include <ArduinoJson.h>// Replace with your network credentials
const char* ssid = "REPLACE_WITH_YOUR_SSID";
const char* password = "REPLACE_WITH_YOUR_PASSWORD";

// Initialize Telegram BOT
#define BOTtoken "XXXXXXXXXX:XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"  // your Bot Token (Get from Botfather)// Use @myidbot to find out the chat ID of an individual or a group
// Also note that you need to click "start" on a bot before it can
// message you
#define CHAT_ID "XXXXXXXXXX"#ifdef ESP8266
  X509List cert(TELEGRAM_CERTIFICATE_ROOT);
#endif

WiFiClientSecure client;
UniversalTelegramBot bot(BOTtoken, client);

// Checks for new messages every 1 second.
int botRequestDelay = 1000;
unsigned long lastTimeBotRan;

const int ledPin = 2;
bool ledState = LOW;

// Handle what happens when you receive new messages
void handleNewMessages(int numNewMessages) {
  Serial.println("handleNewMessages");
  Serial.println(String(numNewMessages));

  for (int i=0; i<numNewMessages; i++) {
    // Chat id of the requester
    String chat_id = String(bot.messages[i].chat_id);
    if (chat_id != CHAT_ID){
      bot.sendMessage(chat_id, "Unauthorized user", "");
      continue;
    }

    // Print the received message
    String text = bot.messages[i].text;
    Serial.println(text);

    String from_name = bot.messages[i].from_name;

    if (text == "/start") {
      String welcome = "Welcome, " + from_name + ".\n";
      welcome += "Use the following commands to control your outputs.\n\n";
      welcome += "/led_on to turn GPIO ON \n";
      welcome += "/led_off to turn GPIO OFF \n";
      welcome += "/state to request current GPIO state \n";
      bot.sendMessage(chat_id, welcome, "");
    }

    if (text == "/led_on") {
      bot.sendMessage(chat_id, "LED state set to ON", "");
      ledState = HIGH;
      digitalWrite(ledPin, ledState);
    }

    if (text == "/led_off") {
      bot.sendMessage(chat_id, "LED state set to OFF", "");
      ledState = LOW;
      digitalWrite(ledPin, ledState);
    }

    if (text == "/state") {
      if (digitalRead(ledPin)){
        bot.sendMessage(chat_id, "LED is ON", "");
      }
      else{
        bot.sendMessage(chat_id, "LED is OFF", "");
      }
    }
  }
}

void setup() {
  Serial.begin(115200);

  #ifdef ESP8266configTime(0, 0, "pool.ntp.org");      // get UTC time via NTP
    client.setTrustAnchors(&cert); // Add root certificate for api.telegram.org
  #endifpinMode(ledPin, OUTPUT);
  digitalWrite(ledPin, ledState);

  // Connect to Wi-Fi
  WiFi.mode(WIFI_STA);
  WiFi.begin(ssid, password);
  #ifdef ESP32
    client.setCACert(TELEGRAM_CERTIFICATE_ROOT); // Add root certificate for api.telegram.org
  #endifwhile (WiFi.status() != WL_CONNECTED) {
    delay(1000);
    Serial.println("Connecting to WiFi..");
  }
  // Print ESP32 Local IP Address
  Serial.println(WiFi.localIP());
}`

* Fill in your network information, chatID and bottoken in this section of the code. I recommend using mobile hotspot. You can find your SSID and network password in
const char* ssid = "REPLACE_WITH_YOUR_SSID";
const char* password = "REPLACE_WITH_YOUR_PASSWORD";

#define BOTtoken "XXXXXXXXXX:XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX"
#define CHAT_ID "XXXXXXXXXX"#ifdef ESP8266”

![Screenshot%202023-10-09%20125506](https://github.com/roobodje/IoT/assets/118179204/58b71163-3e44-47e6-8a28-f574a092b5c2)

# Step 4: Possible errors
After uploading the code, the ESP8266 will attempt to connect to Wi-Fi and send messages to Telegram. Here are some potential errors and how to address them:

* Wi-Fi Connection Error:
Check if the Wi-Fi credentials are correctly set in the code.
Ensure that the ESP8266 is within the range of the Wi-Fi network.
* Telegram Bot API Connection Error:
Verify that the API token is correctly entered in the code.
Ensure that the ESP8266 has internet access.
* No Messages Sent:
Confirm that the Chat ID is correctly entered in the code.
Ensure that the ESP8266 calls the publishToTelegramChat function to send messages.
* Other Errors:
Check the serial monitor in the Arduino IDE for error messages and troubleshoot accordingly.
