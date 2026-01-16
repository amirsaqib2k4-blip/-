<!DOCTYPE html>
<html lang="ur">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no">
    <title>دفاع صحابہ کانفرنس فریم</title>
    <script src="https://unpkg.com/fabric@5.3.0/dist/fabric.min.js"></script>
    <style>
        body { font-family: 'Tahoma', sans-serif; background-color: #e8f5e9; text-align: center; margin: 0; padding: 10px; }
        .container { max-width: 500px; margin: auto; background: white; border-radius: 15px; padding: 20px; box-shadow: 0 4px 10px rgba(0,0,0,0.2); }
        .header { background: #1b5e20; color: white; padding: 10px; border-radius: 10px; margin-bottom: 15px; }
        #canvas-wrapper { position: relative; border: 2px solid #1b5e20; border-radius: 10px; overflow: hidden; margin-bottom: 15px; background: #fff; }
        .btn { background: #c62828; color: white; padding: 12px 20px; border-radius: 5px; cursor: pointer; display: block; width: 100%; font-weight: bold; border: none; font-size: 16px; margin-bottom: 10px; text-decoration: none; box-sizing: border-box; }
        .btn-save { background: #2e7d32; }
        input[type="file"] { display: none; }
        p { font-size: 13px; color: #555; }
    </style>
</head>
<body>

<div class="container">
    <div class="header">
        <h3>اپنی تصویر فریم میں لگائیں</h3>
    </div>

    <div id="canvas-wrapper">
        <canvas id="main-canvas"></canvas>
    </div>

    <label for="img-input" class="btn">📷 اپنی فوٹو منتخب کریں</label>
    <input type="file" id="img-input" accept="image/*">

    <button class="btn btn-save" onclick="downloadMe()">✅ گیلری میں محفوظ کریں</button>
    <p>تصویر کو انگلی سے ہلا کر فریم کے اندر صحیح جگہ پر سیٹ کریں۔</p>
</div>

<script>
    const canvas = new fabric.Canvas('main-canvas');
    
    // موبائل کے حساب سے کینوس کا سائز
    const size = Math.min(window.innerWidth - 60, 450);
    canvas.setWidth(size);
    canvas.setHeight(size);

    // آپ کے ڈیزائن کا لنک (یہاں آپ نے اپنی تصویر کا لنک ڈالنا ہے)
    const myDesignUrl = 'multan_design.png'; 

    // 1. فریم لوڈ کریں
    fabric.Image.fromURL(myDesignUrl, function(img) {
        img.scaleToWidth(canvas.width);
        img.selectable = false;
        img.evented = false;
        canvas.setOverlayImage(img, canvas.renderAll.bind(canvas));
    }, { crossOrigin: 'anonymous' });

    // 2. یوزر کی تصویر لوڈ کریں
    document.getElementById('img-input').onchange = function(e) {
        const file = e.target.files[0];
        const reader = new FileReader();
        reader.onload = function(f) {
            fabric.Image.fromURL(f.target.result, function(img) {
                img.scaleToWidth(size * 0.8);
                canvas.add(img);
                img.center();
                canvas.sendToBack(img); // تصویر فریم کے پیچھے رہے گی
            });
        };
        reader.readAsDataURL(file);
    };

    // 3. ڈاؤن لوڈ کریں
    function downloadMe() {
        const dataURL = canvas.toDataURL({ format: 'png', quality: 1 });
        const link = document.createElement('a');
        link.download = 'defense_sahaba_photo.png';
        link.href = dataURL;
        link.click();
    }
</script>

</body>
</html>
