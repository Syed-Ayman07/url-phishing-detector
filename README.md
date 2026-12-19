# URL Phishing Detector

A web application that examines a submitted web address and classifies it as **likely legitimate** or **potentially phishing**, using structural features of the URL and a trained machine-learning model.

Built as an internship project by **Syed Ayman**, **Mir Hamed Ali**, and **Syed Ahmed Adnan**, B.E. Computer Science and Engineering students at Lords Institute of Engineering and Technology, Hyderabad, under the guidance of Zayed Ali.

> This tool is an awareness and screening aid. A prediction is not a guarantee that a website is safe.

## Why this project?

Phishing attackers create deceptive links that imitate genuine websites to steal passwords and payment details. Blocklists miss newly created links, and fixed rules are easy to bypass. This project explores a machine-learning approach: learn the patterns that tend to appear in phishing URLs and use them to flag suspicious links before a user opens them.

## How it works

1. The user pastes a URL into a simple web page.
2. The Flask backend validates the input.
3. Structural features are extracted from the URL text only — the submitted site is never visited.
4. The feature vector is passed to a trained classification model.
5. The prediction is shown with a caution that predictions can be wrong.

### Example URL features

| Feature | Why it can matter |
| --- | --- |
| URL length | Very long addresses can hide the real destination |
| Number of dots / subdomains | Many subdomains can imitate a trusted brand |
| Number of hyphens or digits | Unusual in short, genuine domain names |
| Presence of `@` symbol | Can hide the real host in the address |
| IP address used as host | Genuine sites normally use domain names |
| Uses HTTPS | Absence is a weak warning sign; presence is not proof of safety |
| Other unusual symbols | Encoded or special characters can obscure the address |

## Tech stack

- **Python 3** — application logic and URL feature processing
- **Flask** — web framework connecting the page to the Python backend
- **HTML** — input form and result page
- **Scikit-learn** — training and evaluating the classification model
- **Pandas / NumPy** — dataset handling and numerical operations

## System design

The application is modular, so each part can be improved independently:

- **Input module** — collects and validates the URL from the HTML form
- **Feature module** — converts the URL into the same attributes used during model training
- **Prediction module** — loads the trained classifier and returns a class label
- **Presentation module** — shows a readable result with a safety disclaimer
- **Model training (offline)** — prepares the labelled dataset, trains and evaluates the classifier, and saves the model for the web app

A key rule of the design: the feature-extraction code used at prediction time must be identical to the code used during training — same features, same order, same format.

## Testing approach

The application is tested through its web page with:

- Known legitimate URLs
- Known phishing URLs
- Empty input (validation message expected)
- Malformed URLs (safe error handling, no crash)

Model quality should be judged with accuracy, precision, recall, F1-score, and a confusion matrix on data not used for training — accuracy alone can hide poor detection of phishing URLs.

## Limitations

- Analyses only the structure of the URL; it does not inspect page content or prove a site's identity
- Cannot guarantee protection against newly created attacks
- Prediction quality depends on the quality and coverage of the training dataset
- Legitimate sites can have unusual URLs, and phishing sites may use convincing addresses
- Should be treated as one layer of awareness, not a replacement for browser protections

## Future scope

- Evaluate the model on a larger, more diverse dataset
- Show a confidence score where the model supports a meaningful one
- Explain which URL characteristics contributed to a warning
- Explore integration with URL reputation services such as Google Safe Browsing or VirusTotal
- Add a browser extension after a careful privacy and security review

## About me

I'm a third-year B.E. Computer Science student interested in Cloud/DevOps and Python development, with skills in Linux, Git, Python/Flask, HTML/CSS, MySQL, C++, Java, and foundational AWS.

- LinkedIn: https://www.linkedin.com/in/syed-ayman-6a930b426
