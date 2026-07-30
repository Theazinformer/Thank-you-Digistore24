<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Thank You! 🎉</title>
    <style>
        /* --- RESET & BASE --- */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Roboto, system-ui, -apple-system, sans-serif;
            background: linear-gradient(145deg, #f6f9fc 0%, #e9f1f8 100%);
            min-height: 100vh;
            display: flex;
            align-items: center;
            justify-content: center;
            padding: 24px;
            margin: 0;
        }

        /* --- CARD CONTAINER --- */
        .thankyou-card {
            max-width: 680px;
            width: 100%;
            background: #ffffff;
            border-radius: 40px;
            padding: 50px 44px 44px;
            box-shadow: 0 30px 60px -20px rgba(0, 20, 40, 0.25),
                0 12px 28px -8px rgba(0, 0, 0, 0.08);
            text-align: center;
            transition: transform 0.2s ease;
            border: 1px solid rgba(255, 255, 255, 0.5);
        }

        .thankyou-card:hover {
            transform: translateY(-4px);
        }

        /* --- ICON / EMOJI --- */
        .icon-check {
            font-size: 72px;
            line-height: 1;
            margin-bottom: 12px;
            display: block;
        }

        /* --- HEADINGS --- */
        h1 {
            font-size: 36px;
            font-weight: 700;
            color: #0b1a2e;
            margin-bottom: 8px;
            letter-spacing: -0.5px;
        }

        .subhead {
            font-size: 18px;
            font-weight: 500;
            color: #1e3a5f;
            margin-bottom: 6px;
        }

        /* --- CUSTOMER NAME (dynamic) --- */
        .customer-name {
            font-size: 28px;
            font-weight: 600;
            color: #0f2b4b;
            background: #f0f6fe;
            display: inline-block;
            padding: 4px 24px;
            border-radius: 40px;
            margin: 8px 0 16px;
            letter-spacing: -0.3px;
        }

        /* --- DIVIDER --- */
        .divider {
            width: 64px;
            height: 4px;
            background: linear-gradient(90deg, #2a7de1, #6ca6f0);
            border-radius: 4px;
            margin: 18px auto 22px;
        }

        /* --- BODY TEXT --- */
        .message {
            font-size: 17px;
            line-height: 1.7;
            color: #1f3a57;
            margin-bottom: 28px;
            padding: 0 6px;
        }

        .message strong {
            color: #0b2a4a;
        }

        /* --- NEXT STEPS BOX --- */
        .steps-box {
            background: #f7faff;
            border-radius: 24px;
            padding: 24px 28px;
            text-align: left;
            margin: 6px 0 28px;
            border: 1px solid #e6edf6;
        }

        .steps-box h3 {
            font-size: 16px;
            font-weight: 600;
            color: #0b1f35;
            margin-bottom: 12px;
            display: flex;
            align-items: center;
            gap: 8px;
        }

        .steps-box ul {
            list-style: none;
            padding: 0;
            margin: 0;
        }

        .steps-box ul li {
            padding: 8px 0 8px 32px;
            background: url('data:image/svg+xml;utf8,<svg xmlns="http://www.w3.org/2000/svg" width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="%232a7de1" stroke-width="3" stroke-linecap="round" stroke-linejoin="round"><polyline points="20 6 9 17 4 12"/></svg>') left center no-repeat;
            background-size: 18px;
            font-size: 15px;
            color: #1c3857;
            border-bottom: 1px solid #eaf0f7;
        }

        .steps-box ul li:last-child {
            border-bottom: none;
        }

        /* --- REQUIRED DIGISTORE24 NOTE --- */
        .digi-note {
            font-size: 13px;
            color: #4b6a8c;
            background: #f0f5fc;
            padding: 14px 16px;
            border-radius: 40px;
            display: inline-block;
            margin: 8px 0 22px;
            border: 1px solid #dce6f2;
            font-weight: 500;
            letter-spacing: 0.2px;
        }

        /* --- BUTTON --- */
        .btn-primary {
            display: inline-block;
            background: #1a5fb0;
            color: #ffffff;
            font-weight: 600;
            font-size: 18px;
            padding: 16px 44px;
            border-radius: 60px;
            text-decoration: none;
            transition: all 0.25s ease;
            border: none;
            cursor: pointer;
            box-shadow: 0 8px 18px -6px rgba(26, 95, 176, 0.35);
        }

        .btn-primary:hover {
            background: #0f4a8f;
            transform: scale(1.02);
            box-shadow: 0 12px 26px -8px rgba(26, 95, 176, 0.45);
        }

        .btn-primary:active {
            transform: scale(0.97);
        }

        /* --- FOOTER --- */
        .footer {
            margin-top: 32px;
            font-size: 14px;
            color: #6d89aa;
            border-top: 1px solid #e7eef8;
            padding-top: 24px;
        }

        .footer a {
            color: #1a5fb0;
            text-decoration: none;
            font-weight: 500;
        }

        .footer a:hover {
            text-decoration: underline;
        }

        /* --- RESPONSIVE --- */
        @media (max-width: 520px) {
            .thankyou-card {
                padding: 32px 20px 28px;
                border-radius: 28px;
            }

            h1 {
                font-size: 28px;
            }

            .customer-name {
                font-size: 22px;
                padding: 2px 16px;
            }

            .icon-check {
                font-size: 56px;
            }

            .steps-box {
                padding: 18px 16px;
            }

            .btn-primary {
                font-size: 16px;
                padding: 14px 32px;
                width: 100%;
            }

            .digi-note {
                font-size: 12px;
                padding: 10px 14px;
            }
        }

        @media (max-width: 400px) {
            h1 {
                font-size: 24px;
            }
            .subhead {
                font-size: 16px;
            }
            .message {
                font-size: 15px;
            }
        }
    </style>
</head>
<body>

    <div class="thankyou-card">

        <!-- ✅ ICON -->
        <span class="icon-check">✅</span>

        <!-- ✅ HEADING -->
        <h1>Thank You!</h1>
        <p class="subhead">Your order has been confirmed</p>

        <!-- ✅ DYNAMIC CUSTOMER NAME -->
        <!-- Digistore24 will replace [digistore_first_name] with the actual name -->
        <div class="customer-name">[digistore_first_name] 👋</div>

        <div class="divider"></div>

        <!-- ✅ MESSAGE -->
        <p class="message">
            <strong>You're all set!</strong> We've received your order and are processing it right now.<br />
            You'll receive a confirmation email with all the details shortly.
        </p>

        <!-- ✅ NEXT STEPS -->
        <div class="steps-box">
            <h3>📬 What happens next?</h3>
            <ul>
                <li>Check your email inbox (and spam folder) for order confirmation</li>
                <li>If you purchased a digital product, your download link will be in the email</li>
                <li>Need help? Reply to the email or contact us below</li>
            </ul>
        </div>

        <!-- ✅ REQUIRED DIGISTORE24 NOTE (CRITICAL) -->
        <div class="digi-note">
            🔹 The debiting is performed by Digistore24.
        </div>

        <!-- ✅ ACTION BUTTON -->
        <a href="https://www.digistore24.com/find_my_order" class="btn-primary">📂 Track Your Product</a>

        <!-- ✅ FOOTER -->
        <div class="footer">
            <p>
                💬 Questions? <a href="mailto:helpdesk@digistore24.com">helpdesk@digistore24.com</a> &nbsp;·&nbsp;
                <a href="Theazinformer">Visit Our Site</a>
            </p>
        </div>

    </div>

</body>
</html>
