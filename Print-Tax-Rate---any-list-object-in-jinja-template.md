First Check is the list is  not empty , if not empty print the first object as
below

`<div>PRICE : IN SINGAPORE DOLLARS &amp; SUBJECT TO {% if not taxes: %} 0 {%else%} {{taxes[0].rate}}{%endif%}% GST<br></div>`

Result would be either of the below
PRICE : IN SINGAPORE DOLLARS & SUBJECT TO  0 % GST
PRICE : IN SINGAPORE DOLLARS & SUBJECT TO  7 % GST