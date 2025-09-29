<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Email Template</title>
    <style>
        body {
            margin: 0;
            padding: 0;
            font-family: Arial, sans-serif;
            background-color: #f4f4f4;
        }

        .email-container {
            max-width: 600px;
            margin: 20px auto;
            background-color: #ffffff;
            border-radius: 10px;
            overflow: hidden;
            box-shadow: 0 4px 8px rgba(0,0,0,0.1);
        }

        .header {
            background-color: #4CAF50;
            color: white;
            text-align: center;
            padding: 20px;
        }

        .content {
            padding: 20px;
            color: #333333;
            line-height: 1.5;
        }

        .content h2 {
            color: #4CAF50;
        }

        .button {
            display: inline-block;
            background-color: #4CAF50;
            color: white;
            padding: 12px 20px;
            text-decoration: none;
            border-radius: 6px;
            margin-top: 10px;
        }

        .footer {
            background-color: #f0f0f0;
            text-align: center;
            padding: 15px;
            font-size: 12px;
            color: #666666;
        }

        @media only screen and (max-width: 600px) {
            .email-container {
                width: 100%;
                margin: 0;
                border-radius: 0;
            }
        }
    </style>
</head>
<body>
    <div class="email-container">
        <div class="header">
            <h1>Welcome to Our Service</h1>
        </div>
        <div class="content">
            <h2>Hello,</h2>
            <p>Thank you for signing up for our service. We are excited to have you on board! Here’s a quick overview to help you get started:</p>
            <ul>
                <li>Feature 1: Easy to use dashboard</li>
                <li>Feature 2: 24/7 customer support</li>
                <li>Feature 3: Exclusive offers and updates</li>
            </ul>
            <a href="#" class="button">Get Started</a>
        </div>
        <div class="footer">
            &copy; 2025 Our Company. All rights reserved.
        </div>
    </div>
</body>
</html>
