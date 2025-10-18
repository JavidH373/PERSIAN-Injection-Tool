# PERSIAN Injection | A Graphical Sqlmap Tool

A graphical tool designed to simplify and accelerate the workflow of using the powerful `sqlmap` for web security specialists and bug bounty hunters. It facilitates the SQL Injection penetration testing process, allowing you to handle everything from database discovery to table data extraction within an intuitive, multi-language interface.

> This project is also being prepared for submission to a national cybersecurity competition hosted by the FATA Police.

---

## ✨ Features

-   **Intuitive Graphical Interface** Run scans with just a few clicks, eliminating the need to memorize complex `sqlmap` commands.

-   **Multi-Language Support** The user interface is available in **English**, **Persian (پارسی)**, **Turkish (Türkçə)**, **Kurdish (کوردی)**, and **Arabic (العربية)**.

-   **Streamlined 3-Step Workflow**
    - **Step ❶ Get Databases:** Discover all available databases on the target.
    - **Step ❷ Get Tables:** List all tables from a selected database.
    - **Step ❸ Dump Data:** Extract the complete contents of a specific table.

-   **Automatic Setup** If `sqlmap` is not found on your system, the tool automatically downloads and configures the latest version.

-   **Built-in Sqlmap Updater** Easily keep your `sqlmap` instance up-to-date from within the tool.

-   **Multi-Tab Support** Manage multiple, independent scanning sessions simultaneously in separate tabs.

-   **Graphical Results Display** Scan results (databases, tables, and their content) are presented in clean, easy-to-read tables.

-   **One-Click Copy** Simply double-click any data in the results table to copy it to your clipboard.

---

## 🚀 Installation

To get started with PERSIAN Injection, follow these simple steps:

1.  **Download the Executable:** Download the latest release of `PERSIAN_Injection.exe` from the **[Releases](https://github.com/JavidH373/PERSIAN-Injection-Tool/releases)** section of this GitHub repository. 
    *(Note: Remember to update this link to your actual repository releases page.)*

2.  **Run the Application:** Execute the downloaded `PERSIAN_Injection.exe` file. On the first launch, the tool will automatically check for and download `sqlmap` if it's not detected on your system.

3.  **Prerequisite (Python):** This tool requires **Python** to be installed on your system and correctly added to your system's `PATH` environment variable for `sqlmap` to function correctly. If Python is not found, the tool will display an alert and provide a link to the official Python download page.

---

## 🛠️ Usage

Once installed, simply launch `PERSIAN_Injection.exe`. In the application:
1.  Enter your target URL in **Step ❶** and click **Execute**.
2.  Follow the workflow by double-clicking on the results displayed in the tables to progress through **Step ❷** (Get Tables) and **Step ❸** (Dump Data).

---

### Additional Links:
📱 **Telegram Channel: [H373_Team](https://t.me/h373_team)**

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## ⚠️ Disclaimer

> This tool is intended for **educational**, **research**, and **authorized legal purposes** (e.g., bug bounty programs, authorized penetration testing) only. The developer assumes no liability and is not responsible for any misuse or damage caused by this program. Always obtain proper authorization before scanning any system.
