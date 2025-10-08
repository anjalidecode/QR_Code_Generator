📱 Generate a QR Code with Python 🖼️

## 🌟 Overview
Learn to create stylish QR codes in Python using the `qrcode` and `Pillow` libraries. QR codes are handy for sharing links or information easily—just scan with a phone!

## 🧰 Prerequisites & Versions
- Python fundamentals
- Python 3.10
- qrcode 7.3.1
- Pillow 9.2.0

## 🛠️ Setup
Install the required libraries by running:
pip install qrcode pillow

## 💻 Code Example
import qrcode

website_link = 'Your_website_link_here'

### Create QRCode object, customize as needed
qr = qrcode.QRCode(version = 1, box_size = 5, border = 5)
qr.add_data(website_link)
qr.make()

### Generate image, set colors
img = qr.make_image(fill_color = 'black', back_color = 'white')
img.save('Your_qr.png')

## 🚀 Instructions
1. Edit `website_link` with your own URL or text 🌐  
2. Customize the `QRCode` parameters for different sizes and styles ⚙️  
3. Save this code as `qr_code.py` (do **not** use `qrcode.py` as file name!)  
4. Run the script with:
   python3 qr_code.py
5. Your QR code image (`Your_qr.png`) will appear in your folder 🖼️

## 💡 Tips & Tricks
- Accept input from users with the `input()` function 📝  
- Try new colors and border sizes 🎨  
- Generate multiple QR codes easily 🎉  

🎊 Congrats! You’ve learned how to generate QR codes with Python!
