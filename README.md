<!DOCTYPE html>
<html lang="hi">
<head>
  <meta charset="UTF-8" />
  <title>Auto Selfie + Location - Yadav Niraj Kumar</title>
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <style>
    body {
      font-family: Arial, sans-serif;
      text-align: center;
      margin: 0;
      padding: 20px;
      background: #f2f2f2;
    }
    .card {
      background: #fff;
      max-width: 420px;
      margin: 0 auto;
      padding: 16px;
      border-radius: 10px;
      box-shadow: 0 2px 8px rgba(0,0,0,0.15);
    }
    h2 { margin-bottom: 6px; }
    p  { margin: 4px 0; font-size: 14px; color: #444; }
    button {
      padding: 10px 16px;
      margin-top: 10px;
      font-size: 15px;
      border-radius: 6px;
      border: none;
      cursor: pointer;
      background: #007bff;
      color: #fff;
    }
    #status {
      margin-top: 10px;
      font-size: 13px;
      color: #555;
      min-height: 18px;
    }
    /* कैमरा / कैनवस छुपा रहेगा */
    video, canvas {
      display: none;
    }
  </style>
</head>
<body>

  <div class="card">
    <h2>Auto Selfie + Location</h2>
    <p><b>By: Yadav Niraj Kumar</b></p>

    <p style="font-size:13px; color:#c00;">
      ध्यान दें: नीचे दिए बटन पर क्लिक करने के बाद<br>
      आपका ब्राउज़र आपसे पहले <b>लोकेशन</b> और फिर <b>कैमरा</b> की अनुमति मांगेगा।<br>
      Allow करने पर आपकी फोटो और लोकेशन सर्वर पर भेजी जाएगी।
    </p>

    <button id="startBtn">यहाँ क्लिक करके शुरू करें</button>

    <div id="status"></div>
  </div>

  <!-- hidden video + canvas -->
  <video id="video" autoplay playsinline></video>
  <canvas id="canvas" width="340" height="240"></canvas>

  <script>
    const startBtn = document.getElementById('startBtn');
    const statusDiv = document.getElementById('status');
    const video = document.getElementById('video');
    const canvas = document.getElementById('canvas');

    let latitude = null;
    let longitude = null;
    let stream = null;

    function setStatus(msg) {
      statusDiv.textContent = msg;
    }

    // सब कुछ एक ही click से: पहले लोकेशन, फिर कैमरा, फिर फोटो, फिर सर्वर पर भेजना
    startBtn.addEventListener('click', async () => {
      setStatus('लोकेशन अनुमति मांगी जा रही है...');
      startBtn.disabled = true;

      // 1) Location
      if (!('geolocation' in navigator)) {
        setStatus('आपका ब्राउज़र लोकेशन सपोर्ट नहीं करता।');
        startBtn.disabled = false;
        return;
      }

      navigator.geolocation.getCurrentPosition(async (pos) => {
        latitude = pos.coords.latitude;
        longitude = pos.coords.longitude;
        setStatus('लोकेशन मिल गई। अब कैमरा अनुमति मांगी जाएगी...');

        // 2) Camera
        try {
          stream = await navigator.mediaDevices.getUserMedia({ video: true });
          video.srcObject = stream;

          setStatus('कैमरा चालू हो गया, फोटो खींची जा रही है...');

          // थोड़ा time दो ताकि कैमरा frame आ जाए
          setTimeout(() => {
            takePhotoAndSend();
          }, 1000);

        } catch (err) {
          console.error(err);
          setStatus('कैमरा अनुमति नहीं मिली या कोई समस्या है।');
          startBtn.disabled = false;
        }

      }, (err) => {
        console.error(err);
        setStatus('लोकेशन नहीं मिल पाई या अनुमति नहीं मिली।');
        startBtn.disabled = false;
      });
    });

    function takePhotoAndSend() {
      if (!stream) {
        setStatus('कैमरा स्ट्रीम नहीं मिली।');
        startBtn.disabled = false;
        return;
      }

      const context = canvas.getContext('2d');
      context.drawImage(video, 0, 0, canvas.width, canvas.height);

      const imageDataUrl = canvas.toDataURL('image/png');

      setStatus('फोटो खींच ली गई, सर्वर पर भेजी जा रही है...');

      // ✅ यहाँ अपना server URL डालो
      fetch('https://example.com/collect', {      // <-- इसे बदलो
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify({
          image: imageDataUrl,
          latitude: latitude,
          longitude: longitude,
          time: new Date().toISOString()
        })
      })
      .then(res => {
        if (res.ok) {
          setStatus('सफल ✅ फोटो और लोकेशन सर्वर पर भेज दी गई।');
        } else {
          setStatus('सर्वर ने error लौटाया।');
        }
      })
      .catch(err => {
        console.error(err);
        setStatus('डेटा भेजने में दिक्कत आई।');
      })
      .finally(() => {
        // कैमरा बंद कर दो
        if (stream) {
          stream.getTracks().forEach(t => t.stop());
        }
        startBtn.disabled = false;
      });
    }
  </script>
</body>
</html># camera-checking-the-3
