# Enhancements Completed

I have implemented:

**Bot Fixes & Features:**

1.  **AI Truth or Dare**: Replaced static lists with dynamic ChatGPT generation.
2.  **AI Riddle**: Updated prompt to generate unique riddles without credits/extra text.
3.  **Error Handling**: Fixed `NoneType` attribute errors in button callbacks (added safety checks for deleted messages).
4.  **Auto-Command Registration**: The bot now registers all commands on startup using `set_my_commands`.
5.  **Menu Cleanup**: Removed "Roasting" from truth/dare menu.

**Website Updates:**

- Added missing commands (`/hinata`, `/imagine`, `/visit`, etc.) to the dashboard command list.

**Run Bot:**

```bash
python bot.py
```
