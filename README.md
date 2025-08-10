# trading-bot
from flask import Flask import threading  app = Flask('')  @app.route('/') def home():     return "Trading Bot is Running!"  def run():     app.run(host='0.0.0.0', port=8080)  threading.Thread(target=run).start()
