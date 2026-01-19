[Uploading js…]()<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>STILL</title>
    <style>
        body {
            background-color: #ffffff;
            font-family: Arial, sans-serif;
            text-align: center;
            padding: 100px 20px;
            color: #111111;
        }
        img {
            max-width: 200px;
            margin-bottom: 40px;
        }
        h1 {
            font-size: 36px;
            margin-bottom: 20px;
        }
        p {
            font-size: 20px;
            line-height: 1.8;
            margin: 10px 0;
        }
        .buttons {
            margin-top: 50px;
        }
        button {
            padding: 12px 25px;
            font-size: 16px;
            margin: 10px;
            cursor: pointer;
            border: 1px solid #111111;
            background-color: #ffffff;
            color: #111111;
            border-radius: 8px;
            transition: 0.2s;
        }
        button:hover {
            background-color: #111111;
            color: #ffffff;
        }
        #walletInfo {
            margin-top: 20px;
            font-weight: bold;
        }
    </style>
</head>
<body>

    <!-- Logo -->
    <img src="assets/STILL_Logo.svg" alt="STILL Logo">

    <!-- Core Narrative -->
    <p>STILL exists.</p>
    <p>Not to be loud.<br>
       Not to be flashy.<br>
       Not to be rushed.</p>
    <p>We are here for the long view.<br>
       We are here for time itself.</p>

    <!-- Navigation Buttons -->
    <div class="buttons">
        <button onclick="window.open('manifesto.html','_blank')">Read Manifesto</button>
        <button onclick="window.open('project.html','_blank')">Project Basics</button>
        <button id="connectWallet">Connect Wallet</button>
    </div>

    <!-- Wallet Info -->
    <div id="walletInfo"></div>

    <!-- JavaScript for Wallet Connection -->
    <script>
        const connectButton = document.getElementById("connectWallet");
        const walletInfo = document.getElementById("walletInfo");

        connectButton.addEventListener("click", async () => {
            try {
                const provider = window.solana;
                if (!provider || !provider.isPhantom) {
                    alert("Please install Phantom Wallet to connect.");
                    return;
                }

                const resp = await provider.connect();
                const publicKey = resp.publicKey.toString();

                walletInfo.innerHTML = `
                    <p>Wallet Connected: ${publicKey}</p>
                    <p>Tenure: 0 days</p>
                    <p>Influence: 0</p>
                    <p>Continuity Marks: 0</p>
                `;
            } catch (err) {
                console.error(err);
                walletInfo.innerHTML = `<p style="color:red;">Failed to connect wallet.</p>`;
            }
        });
    </script>

</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>STILL Manifesto</title>
    <style>
        body {
            background-color: #ffffff;
            font-family: Arial, sans-serif;
            font-size: 18px;
            line-height: 1.6;
            text-align: center;
            color: #111111;
            padding: 50px;
        }
        h1 {
            font-size: 36px;
            margin-bottom: 30px;
        }
        h2 {
            font-size: 28px;
            margin-top: 30px;
            margin-bottom: 20px;
        }
        p {
            max-width: 700px;
            margin: 0 auto 20px;
        }
        a {
            display: inline-block;
            margin-top: 30px;
            text-decoration: none;
            color: #111111;
            font-weight: bold;
        }
        @media (max-width: 600px) {
            body {
                padding: 20px;
                font-size: 16px;
            }
            h1 {
                font-size: 28px;
            }
            h2 {
                font-size: 22px;
            }
        }
    </style>
</head>
<body>

    <h1>STILL Manifesto</h1>

    <p>STILL exists.</p>

    <p>Not to be loud.<br>
    Not to be flashy.<br>
    Not to be rushed.</p>

    <p>We are here for the long view.<br>
    We are here for time itself.</p>

    <h2>1. Philosophy</h2>
    <p>Presence matters. Holding STILL is more than owning tokens — it is a record of participation in time.</p>
    <p>Silence is strength. We speak only when it has weight, when memory and continuity demand acknowledgment.</p>
    <p>Time compounds. The longer we exist, the more meaning accrues — not through hype, but through persistence.</p>

    <h2>2. Mechanics</h2>
    <p><strong>Tenure:</strong> tokens measure presence, not speculation. The days you hold define your influence.</p>
    <p><strong>Influence:</strong> slowly grows with time, subtle and deterministic. It reflects commitment, not greed.</p>
    <p><strong>Memory and Continuity Marks:</strong> milestones are acknowledged minimally. They preserve history, not hype.</p>

    <h2>3. Governance and Community</h2>
    <p>Aligned incentives: holders benefit from presence, founders benefit from continuity.</p>
    <p>Quiet recognition: early adopters, long-term holders, and patient participants gain symbolic prestige.</p>
    <p>Non-hype ecosystem: no games, no contests, no artificial velocity. Presence is the only metric.</p>

    <h2>4. Founder Commitment</h2>
    <p>The founder stake is vested, not dumped.</p>
    <p>Micro accrual and rewards are aligned with long-term holding, not quick profits.</p>
    <p>The founder acts as a custodian of time, not a speculator.</p>

    <h2>5. Identity</h2>
    <p>Minimalism: symbols, interface, and communication are clean and timeless.</p>
    <p>Continuity over novelty: every action reinforces the project’s history, not short-term trends.</p>
    <p>Artifact mindset: STILL is not a product to chase attention. It is an artifact to survive.</p>

    <h2>6. The Rule of Silence</h2>
    <p>Speak rarely. Speak meaningfully.</p>
    <p>Let time itself be the voice.</p>
    <p>Every mark, every acknowledgment, exists only when it matters.</p>
    <p>STILL is not about what you see today, or tomorrow.<br>
    It is about the quiet accumulation of presence.<br>
    It is about the slow weight of time.<br>
    It is about surviving — patiently, minimally, indefinitely.</p>

    <p>We are STILL.</p>

    <a href="index.html">← Back to Home</a>

</body>
</html>

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>STILL – Project Basics</title>
    <style>
        body {
            background-color: #ffffff;
            font-family: Arial, sans-serif;
            color: #111111;
            padding: 50px 20px;
            max-width: 900px;
            margin: 0 auto;
        }
        h1, h2 {
            text-align: center;
            margin-bottom: 20px;
        }
        p, li {
            line-height: 1.6;
            margin: 10px 0;
            font-size: 16px;
        }
        ul {
            margin-left: 20px;
        }
        a {
            display: inline-block;
            margin-top: 20px;
            text-decoration: none;
            color: #111111;
            font-weight: bold;
        }
    </style>
</head>
<body>

    <h1>STILL – Project Basics</h1>

    <h2>Coin Information</h2>
    <p><strong>Coin Name:</strong> STILL</p>
    <p><strong>Symbol / Visual Mark:</strong> ☾ (crescent moon)</p>
    <p><strong>Total Supply:</strong> 1,000,000,000 STILL</p>
    <p><strong>Founder Allocation:</strong> 7% (70,000,000 STILL, 3-year linear vesting)</p>
    <p><strong>Public Supply:</strong> 93%</p>
    <p><strong>Minimal Liquidity Pool:</strong> 1–5% on Raydium/Orca</p>

    <h2>Philosophy & Manifesto</h2>
    <ul>
        <li>STILL exists. Not to be loud. Not to be flashy. Not to be rushed.</li>
        <li>We are here for the long view and time itself.</li>
        <li>Presence matters: holding STILL records participation in time.</li>
        <li>Silence is strength: speak only when it has weight.</li>
        <li>Time compounds: long-term persistence creates meaning, not hype.</li>
        <li>Artifact mindset: STILL is not a product to chase attention; it is an artifact to survive.</li>
        <li>Rule of Silence: speak rarely, meaningfully, and let time itself be the voice.</li>
    </ul>

    <h2>Founder Allocation & Vesting</h2>
    <p>Total: 70,000,000 STILL (7% of supply)</p>
    <p>Vesting: 3 years, linear monthly vesting</p>
    <p>Uses: operational costs, treasury buffer, minimal strategic growth</p>

    <h2>Holder Reward System</h2>
    <ul>
        <li><strong>Bronze:</strong> 0–6 months → 0.01% micro accrual/month</li>
        <li><strong>Silver:</strong> 6–12 months → 0.05%</li>
        <li><strong>Gold:</strong> 12–24 months → 0.10%</li>
        <li><strong>Platinum:</strong> 24+ months → 0.20%</li>
    </ul>

    <h2>Omega Mode – Burn & Market-Making</h2>
    <ul>
        <li>50% of trading fees → buys and burns STILL</li>
        <li>50% of trading fees → advanced market-making across multiple wallets</li>
        <li>Benefit: scarcity increases passive value and supports sustainable trading</li>
    </ul>

    <!-- Back to homepage -->
    <a href="index.html">← Back to Home</a>

</body>
</html>

