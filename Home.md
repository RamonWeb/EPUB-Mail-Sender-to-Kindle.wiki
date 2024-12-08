Welcome to the EPUB-Mail-Sender-to-Kindle wiki!
1. Installation
Titel: Installation Guide
markdown
# Installation Guide

To get started with the **EPUB Mail Sender for Kindle**, follow these steps:

## Prerequisites

- **Python 3.x** must be installed on your system.
- The following Python packages need to be installed:
  - `Pillow`
  - `Tkinter`
  - `smtplib`

## Steps to Install

1. **Clone the Repository**:
   Clone the repository to your local machine using the following command:
   ```bash
   git clone https://github.com/RamonWeb/EPUB-Mail-Sender-to-Kindle.git
   ```

2. **Install Dependencies**:
   Navigate to the project directory and install the required packages using pip:
   ```bash
   pip install -r requirements.txt
   ```

   Alternatively, you can install each package individually:
   ```bash
   pip install Pillow
   pip install tkinter
   ```

3. **Ensure Python is Installed**:
   Verify that Python 3.x is installed and running correctly:
   ```bash
   python --version
   ```

4. **Run the Program**:
   To run the program, simply double-click on `Kindle_Send_Updated.pyw` or run it from the terminal:
   ```bash
   python Kindle_Send_Updated.pyw
   ```

Now, you should be ready to use the program and configure it to send EPUB files to your Kindle device.

2. Usage
Titel: How to Use the EPUB Mail Sender for Kindle
markdown
# How to Use the EPUB Mail Sender for Kindle

The **EPUB Mail Sender for Kindle** program allows you to send EPUB files to your Kindle device directly from your computer. Here's how to use it.

## Step-by-Step Guide

1. **Launch the Program**:
   - Double-click `Kindle_Send_Updated.pyw` to start the program.

2. **Configure the Settings**:
   - **Source Folder**: Select the folder where your EPUB files are stored.
   - **Backup Folder**: Set the folder where sent EPUB files will be moved after they are sent.
   - **SMTP Server**: Configure the SMTP server to send emails (e.g., `smtp.t-online.de`).
   - **SMTP Port**: Set the port for the SMTP server (usually 587 for T-Online).
   - **Sender Email**: Enter the email address used for sending the files.
   - **Receiver Emails**: Enter the Kindle email addresses to which the EPUB files will be sent. You can add up to two Kindle email addresses.

3. **Preview Files**:
   - After configuring the program, click the **Preview** button to see which EPUB files are ready to be sent from the selected source folder.

4. **Send the Files**:
   - Select the EPUB files to send, then click **Send** to email the files to the configured Kindle email addresses.

5. **Files Moved to Backup**:
   - After sending, the EPUB files are moved to the backup folder to avoid sending the same file again.

## Troubleshooting

- **No Files Found**: If no files appear in the preview, ensure your source folder contains `.epub` files.
- **SMTP Errors**: Double-check your SMTP settings to ensure the email server, port, and login credentials are correct.

3. Configuration
Titel: Configuration Options
markdown
# Configuration Options

The **EPUB Mail Sender for Kindle** allows you to configure various settings to suit your needs. Here is a breakdown of the configuration options available in the program.

## Available Configuration Options

- **Source Folder**: This is the folder where the EPUB files to be sent are stored. Set this path to the directory containing your books.

- **Backup Folder**: After an EPUB file is sent to the Kindle address, it is moved to this folder to avoid duplication. Choose a location to store sent files.

- **SMTP Server**: This is the mail server used to send emails. Common servers include:
  - **T-Online**: `securesmtp.t-online.de`
  - **Gmail**: `smtp.gmail.com`

- **SMTP Port**: The port for the SMTP server, usually **587** for secure sending.

- **Sender Email**: This is the email address from which the EPUB files will be sent. It is used to authenticate with the SMTP server.

- **Receiver Emails**: These are the email addresses of your Kindle devices. You can set up **two** Kindle email addresses. For example:
  - `example@kindle.com`
  - `secondkindle@kindle.com`

- **Save Configuration**: Once you've set all options, click "Save" to store them for future use.

## Configuring the SMTP Server

Make sure that the SMTP settings are correct. Here's an example for Gmail:

- SMTP Server: `smtp.gmail.com`
- SMTP Port: `587`
- Sender Email: `your-email@gmail.com`
- Password: **Use an App-Specific Password** for Gmail accounts with 2FA enabled.

If you're using a different email provider, adjust the server and port settings accordingly.

## Configuration File (`config.json`)

The configuration is stored in a JSON file (`config.json`), which includes the following:

```json
{
    "source_folder": "C:/epub",
    "sent_folder": "C:/epub/backup",
    "smtp_server": "securesmtp.t-online.de",
    "smtp_port": 587,
    "username": "send_email@t-online.de",
    "password": "asdkalsdkald",
    "kindle1": "bsp1@kindle.com",
    "kindle2": "bsp2@kindle.com",
    "active_kindle": "kindle1"
}




