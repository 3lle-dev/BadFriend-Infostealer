# BadFriend Infostealer👹
A PowerShell proof of concept that shows how an infostealer collects data from a Windows session and sends it out through Discord. Built for research, education and authorised testing.

📖 **How it works, its limits and how to detect it:** [lucasquintao.it/badfriend](https://lucasquintao.it/badfriend/)

![finalThumbnail](https://github.com/user-attachments/assets/3103b146-27a2-418c-8034-c165793fd091)


## Overview👀
This tool is written in PowerShell and uses various methods to exfiltrate data.
Currently, it can exfiltrate the following information:

- Wi-Fi credentials
- Credentials stored in Chromium-based browsers (to decrypt them, use `decrypt.py`)
- Browsing history
- Cookies

## Demo📽

🔗 https://youtu.be/zQyf3deMcZw

## Usage😼
To exfiltrate data, the tool creates temporary files on the host machine, which are deleted after the exfiltration process. These files are then uploaded to a Discord server specified by you using the variable `$hookUrl`.
Hence, to use the tool you need to set up a Discord server👻

The video below shows how to create a webhook. It takes less than one minute.

🔗 https://www.youtube.com/watch?v=fKksxz2Gdnc

Once the server is set up, you can run the tool however you prefer. In the demo, I used a **USB Rubber Ducky** configured using this [repository](https://github.com/dbisu/pico-ducky?tab=readme-ov-file).

## Disclaimer🚨

This tool is provided strictly for **educational and research purposes**. I am not responsible for any misuse. Unauthorized access to systems and data is illegal. Use this responsibly and only in environments where you have explicit permission.

👾 **Enjoy hacking (ethically)!** If you find bugs or have suggestions, feel free to contribute!

💬 **Join the community!** Have questions or want to chat? Join my Discord server: [Join here](https://discord.com/invite/ZRf5PJYGMk)

## Known limitations
- When the tool collects the cookies, it opens the browser for a few seconds to make an API call and then closes it, so the activity is visible to the user.
