## Barcode 

Refer: 
http://barcodes4.me/apidocumentation

Jinja Code

`<img src="http://www.barcodes4.me/barcode/c128a/{{doc.name}}.png" alt="barcode invoice#"></img>`

Code Sample

`<img src="http://www.barcodes4.me/barcode/c128a/019372894476.png" alt="barcode invoice#"></img>`

Result

<img src="http://www.barcodes4.me/barcode/c128a/019372894476.png" alt="barcode invoice#"></img>

Code

`<img src="http://www.barcodes4.me/barcode/c128a/019372894476.png?margin=15&IsTextDrawn=1&IsBorderDrawn=1" alt="barcode invoice#"></img>`

Result 

<img src="http://www.barcodes4.me/barcode/c128a/019372894476.png?margin=15&IsTextDrawn=1&IsBorderDrawn=1" alt="barcode invoice#"></img>


## QR Code

Jinja Code

`<img src="http://www.barcodes4.me/barcode/qr/{{doc.name}}.png?value={{doc.route}}" alt="QR invoice#"></img>`

Code Sample

`<img src="http://www.barcodes4.me/barcode/qr/chair.png?value=https://primemedical.erpnext.com/products/chair-cszzc" alt="QR invoice#"></img>`

Result

<img src="http://www.barcodes4.me/barcode/qr/chair.png?value=https://primemedical.erpnext.com/products/chair-cszzc" alt="QR invoice#"></img>



[greycube.in - ERPNext Partner & Service Provider](https://greycube.in)