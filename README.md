
<div align="center">

# ⚡ DOMAIN SCANNER

### Advanced Domain Scanning Tool

**Developed by MD ABIR HASAN**

[![GitHub Repository](https://img.shields.io/badge/GitHub-Domain--Scanner-black?style=for-the-badge&logo=github)](https://github.com/mdabirhasan221/Domain-Scanner)
[![Version](https://img.shields.io/badge/Version-1.0-blue?style=for-the-badge)](https://github.com/mdabirhasan221/Domain-Scanner)
[![Python](https://img.shields.io/badge/Python-3.x-yellow?style=for-the-badge&logo=python)](https://www.python.org/)

[Repository](https://github.com/mdabirhasan221/Domain-Scanner) • [Report Issues](https://github.com/mdabirhasan221/Domain-Scanner/issues)

</div>

---

## 📌 About

DOMAIN SCANNER is a Python-based command-line domain scanning project featuring an interactive terminal interface.

It allows users to enter a domain, perform the scanning operations implemented in the script, and continue with another domain or exit.

## ✨ Features

- Interactive command-line interface.
- ASCII banner.
- Domain input.
- Scan another domain.
- Exit option.
- Python-based implementation.

*The exact scanning capabilities depend on the modules implemented in `getmain.py`.*

## 🛠️ Requirements

- Python 3
- Internet connection for network-dependent checks.
- Required Python packages used by the script.

The script's dependency installation behavior and reduced functionality when optional packages are unavailable depend on its actual implementation.

---

## 🚀 Installation

### 📱 Termux (Android)

**One-command installation and launch:**

```bash
pkg update -y && pkg install python git -y && git clone https://github.com/mdabirhasan221/Domain-Scanner.git && cd Domain-Scanner && python getmain.py
```

If the repository is already cloned:

```bash
cd Domain-Scanner && python getmain.py
```

### 💻 Windows

**Step 1 — Install Python**

Download Python:

https://www.python.org/downloads/

**Step 2 — Clone the repository**

```bash
git clone https://github.com/mdabirhasan221/Domain-Scanner.git
```

**Step 3 — Open the project directory**

```bash
cd Domain-Scanner
```

**Step 4 — Run the scanner**

```bash
python getmain.py
```

Alternatively:

```bash
py getmain.py
```

---

## 🖥️ Example Usage

Start the scanner:

```bash
python getmain.py
```

Enter a domain:

```text
Enter domain: example.com
```

To scan another domain, enter another domain when prompted.

To exit, select the program's exit option.

*Exact prompts and menu options depend on the source code.*

---

## 📊 Reports & Severity Levels

The report contents depend on the scanning checks implemented in the script.

Common security severity terminology:

| Severity | Description |
|---|---|
| 🔴 Critical | Potentially severe security exposure |
| 🟠 High | Significant security concern |
| 🟡 Medium | Moderate security concern |
| 🔵 Low | Minor security concern |
| ⚪ Informational | General technical information |

These are general definitions, not confirmation that all five levels are implemented.

## 📁 Report Storage

Whether the scanner saves reports to files or displays results only in the terminal must be verified against the actual source code.

---

## ⚠️ Limitations

- Results may be incomplete.
- Some checks may depend on external services.
- Network restrictions may affect scanning.
- Missing packages may reduce functionality.
- Results should be independently verified.
- A successful scan does not guarantee that a domain is secure.

## 🔧 Troubleshooting

**Python not found**

Check that Python 3 is installed and accessible through PATH.

**Module not found**

Check the missing package and the dependency installation behavior in the script.

**Network errors**

Check your internet connection and target domain accessibility.

**Termux installation problems**

Verify that Git and Python are installed and that the repository was cloned successfully.

---

## 🔐 Responsible Use

Use this tool only on domains you own or have explicit authorization to assess.

Unauthorized scanning may violate laws, regulations, or service policies.

The developer is not responsible for misuse of this tool.

---

<div align="center">

### 👨‍💻 Developer

**MD ABIR HASAN**

[GitHub Profile](https://github.com/mdabirhasan221)

**DOMAIN SCANNER — Version 1.0**

⭐ If you find this project useful, consider giving the repository a star!

</div>
