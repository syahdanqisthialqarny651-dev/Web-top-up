const express = require("express");
const axios = require("axios");
const crypto = require("crypto");

const app = express();
app.use(express.json());

// AMBIL DARI ENV (AMAN)
const username = process.env.USERNAME;
const apiKey = process.env.API_KEY;

// SIGN DIGIFLAZZ
function createSign(ref_id) {
  return crypto
    .createHash("md5")
    .update(username + apiKey + ref_id)
    .digest("hex");
}

// WEB UI
app.get("/", (req, res) => {
  res.send(`
  <html>
  <head>
    <title>Oyen Store</title>
    <style>
      body {
        font-family: Arial;
        background: #0f0f0f;
        color: white;
        text-align: center;
      }
      .card {
        background: #1c1c1c;
        padding: 20px;
        margin: 50px auto;
        width: 320px;
        border-radius: 15px;
        box-shadow: 0 0 15px orange;
      }
      input, select, button {
        width: 100%;
        padding: 12px;
        margin-top: 10px;
        border-radius: 8px;
        border: none;
      }
      button {
        background: orange;
        font-weight: bold;
        cursor: pointer;
      }
    </style>
  </head>
  <body>

    <h1>🔥 Oyen Store</h1>

    <div class="card">
      <h3>Top Up Diamond</h3>

      <input id="userId" placeholder="Masukkan ID Game">

      <select id="productCode">
        <option value="ml86">ML 86 Diamond</option>
        <option value="ml172">ML 172 Diamond</option>
      </select>

      <button onclick="topup()">BELI SEKARANG</button>

      <p id="result"></p>
    </div>

    <script>
      async function topup() {
        const userId = document.getElementById("userId").value;
        const productCode = document.getElementById("productCode").value;

        document.getElementById("result").innerText = "Processing...";

        const res = await fetch("/topup", {
          method: "POST",
          headers: {
            "Content-Type": "application/json"
          },
          body: JSON.stringify({ userId, productCode })
        });

        const data = await res.json();
        document.getElementById("result").innerText = JSON.stringify(data);
      }
    </script>

  </body>
  </html>
  `);
});

// API TOP UP
app.post("/topup", async (req, res) => {
  const { userId, productCode } = req.body;

  const ref_id = "INV" + Date.now();

  const data = {
    username: username,
    buyer_sku_code: productCode,
    customer_no: userId,
    ref_id: ref_id,
    sign: createSign(ref_id),
  };

  try {
    const result = await axios.post(
      "https://api.digiflazz.com/v1/transaction",
      data
    );

    res.json(result.data);
  } catch (err) {
    res.json({ error: err.message });
  }
});

// PORT RENDER
const PORT = process.env.PORT || 3000;
app.listen(PORT, () => {
  console.log("Server jalan di port " + PORT);
});
