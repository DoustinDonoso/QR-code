# QR-code
Código diseñado para la creación de códigos QR, ofreciendo una solución fácil de usar para compartir información o URLs.
```python
import qrcode 

website = input('link del sitio web= ')
qr = qrcode.QRCode(version=1, box_size=5, border=5)
qr.add_data(website)
qr.make()

img = qr.make_image(fill_color = 'black', back_color = 'white')
QR_name = input('QR name.png= ')
img.save(QR_name)
```
