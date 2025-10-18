PERSIAN Injection | A Graphical Sqlmap Tool
PERSIAN Injection is a Graphical User Interface (GUI) for Windows that simplifies and accelerates the workflow of using the powerful sqlmap tool. Designed for web security specialists and bug bounty hunters, this tool facilitates the SQL Injection penetration testing process, allowing you to handle everything from database discovery to table data extraction within an intuitive, multi-language interface.

This project is also being prepared for submission to a national cybersecurity competition hosted by the FATA Police.

✨ Key Features
Intuitive Graphical Interface: Run scans with just a few clicks, no need to memorize complex sqlmap commands.

Multi-Language Support: The user interface is available in English, Persian (پارسی), Turkish (Türkçə), Kurdish (کوردی), and Arabic (العربية).

Streamlined 3-Step Workflow:

Get Databases: Discover all available databases on the target.

Get Tables: List all tables from a selected database.

Dump Data: Extract the complete contents of a specific table.

Automatic Setup: If sqlmap is not found on your system, the tool automatically downloads and configures the latest version.

Built-in Sqlmap Updater: Easily keep your sqlmap instance up-to-date from within the tool.

Multi-Tab Support: Manage multiple, independent scanning sessions simultaneously in separate tabs.

Graphical Results Display: Scan results (databases, tables, and their content) are presented in clean, easy-to-read tables.

One-Click Copy: Simply double-click any data in the results table to copy it to your clipboard.

🚀 How It Works
The tool breaks down the complex sqlmap process into three simple, sequential steps:

Step ❶: Get Databases
Simply enter the vulnerable target URL and click Execute. The tool automatically identifies the available databases and lists them in a results table.

Step ❷: Get Database Tables
By double-clicking on a database name from the previous step's results, the tool automatically proceeds to this stage, fetching and displaying all tables within that database.

Step ❸: Get Table Data (Dump)
Similarly, double-clicking on a table name will trigger the final step, which dumps all the data from that table and presents it in a new, comprehensive table.

🛠️ Getting Started
Download the latest release of PERSIAN_Injection.exe.

Run the application. On the first launch, it will automatically download sqlmap if it's not detected.

Enter your target URL in Step ❶ and click Execute.

Follow the workflow by double-clicking on the results to progress through the next steps.

Prerequisite: This tool requires Python to be installed on your system and correctly added to the Windows PATH environment variable. If Python is not found, the tool will display an alert and provide a link to the official Python download page.

📞 Contact & Support
For bug reports, feature requests, or to follow other projects, feel free to connect via our Telegram channel:

Telegram: t.me/H373_Team

⚠️ Disclaimer
This tool is intended for educational, research, and authorized legal purposes (e.g., bug bounty programs, authorized penetration testing) only. The developer assumes no liability and is not responsible for any misuse or damage caused by this program. Always obtain proper authorization before scanning any system.
