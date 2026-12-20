# 💱 Currency Rate Converter

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![API](https://img.shields.io/badge/REST_API-009688?style=for-the-badge)

A responsive and interactive **Currency Rate Converter** built using HTML, CSS, and JavaScript.

The application allows users to convert amounts between different currencies using exchange rates retrieved from an external API.

I developed this project to strengthen my understanding of JavaScript, DOM manipulation, asynchronous programming, and API integration while building a practical web application.

---

## ✨ Features

- 💱 Convert amounts between different currencies.
- 🌍 Select currencies using dropdown menus.
- 🔄 Swap currencies with a single click.
- 🚩 Automatically update country flags based on selected currencies.
- 🌐 Fetch exchange rates using an external API.
- 🔢 Validate user input before conversion.
- 📊 Display converted amounts dynamically.
- ⚠️ Handle API errors when exchange rates are unavailable.
- 📱 Responsive interface for different screen sizes.

---

## 🛠️ Technologies Used

| Technology | Purpose |
|------------|---------|
| HTML5 | Structure of the application |
| CSS3 | Styling and responsive layout |
| JavaScript | Currency conversion logic |
| Fetch API | Retrieving exchange rates |
| Font Awesome | Icons |
| Flags API | Country flag images |

---

## 🌐 APIs Used

### 1. Currency Exchange API

The application retrieves currency exchange rates using the free Currency Exchange API.

**API Repository:**

https://github.com/fawazahmed0/exchange-api

**Example Endpoint:**

```text
https://cdn.jsdelivr.net/npm/@fawazahmed0/currency-api@latest/v1/currencies/usd.json
```

### 2. Flags API

Country flags are displayed dynamically based on the selected currencies.

**Website:**

https://flagsapi.com/

**Example:**

```text
https://flagsapi.com/IN/flat/64.png
```

---

## 📁 Project Structure

```text
Currency-Rate-Convertor/
│
├── index.html
├── style.css
├── script.js
├── codes.js
└── README.md
```

### File Descriptions

- **index.html** - Contains the HTML structure of the application.
- **style.css** - Handles styling, layout, and responsiveness.
- **script.js** - Contains the conversion logic, event handling, and API integration.
- **codes.js** - Stores currency codes and their corresponding country codes.
- **README.md** - Provides project documentation.

---

## 🚀 Getting Started

### Prerequisites

To run this project, you need:

- A modern web browser
- Visual Studio Code (optional)
- An internet connection

### 1. Clone the Repository

Open your terminal and run:

```bash
git clone https://github.com/devanshnegi281-ops/Currency-Rate-Convertor.git
```

### 2. Navigate to the Project Directory

```bash
cd Currency-Rate-Convertor
```

### 3. Run the Application

Open the `index.html` file in your browser.

Alternatively:

1. Open the project in Visual Studio Code.
2. Install the Live Server extension.
3. Right-click `index.html`.
4. Select **Open with Live Server**.

The application will open in your browser.

No additional packages or dependencies need to be installed.

---

## ⚙️ How It Works

1. Enter the amount you want to convert.
2. Select the currency you want to convert from.
3. Select the currency you want to convert to.
4. Click the **Get Exchange Rate** button.
5. The application fetches the exchange rate from the API.
6. The converted amount is calculated and displayed.

Users can also swap the selected currencies using the exchange icon.

### Example

```text
From Currency: USD
To Currency: INR
Amount: 100

Conversion:
100 USD = (100 × Exchange Rate) INR
```

The exchange rate is retrieved dynamically from the API.

---

## 🧠 Concepts Practiced

While developing this project, I worked with several frontend development concepts:

- HTML structure and forms
- CSS Flexbox
- Responsive web design
- JavaScript DOM manipulation
- Event listeners
- JavaScript objects
- Async/Await
- Fetch API
- JSON data handling
- Template literals
- Error handling using Try/Catch
- Dynamic HTML elements
- Input validation

This project helped me understand how JavaScript interacts with external APIs and updates webpage content dynamically.

---

## 🔮 Future Improvements

Some features I plan to explore in future updates include:

- Implementing a fallback exchange-rate API.
- Improving currency validation and supported currency mappings.
- Displaying the last exchange-rate update date.
- Adding currency conversion history.
- Introducing dark mode.
- Improving accessibility and keyboard navigation.
- Adding better loading animations.
- Improving error handling for network failures.

---

## 🤝 Contributing

Suggestions and improvements are welcome.

If you would like to contribute:

1. Fork  Make your changes.
4. Commit your changes.
5. Open a pull request.

---

## 👨‍💻 Author

**Devansh Negi**

GitHub: https://github.com/devanshnegi281-ops

Project Repository:

https://github.com/devanshnegi281-ops/Currency-Rate-Convertor

---

## 📜 Disclaimer

Exchange rates are retrieved from a third-party API and may not reflect real-time market rates.

This project is intended for educational and demonstration purposes.

---

⭐ If you found this project useful, consider giving the repository a star!
