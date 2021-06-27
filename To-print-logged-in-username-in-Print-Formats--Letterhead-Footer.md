To print the logged in user name in print format, we can put the below code in Footer of Letterhead.
<pre>
<code>


<div><div>{% set u = frappe.get_doc("User", frappe.user) %}&nbsp;<br></div>
{{ u.first_name }}&nbsp;{{ u.last_name }}<br></div>

</pre>
</code>
<hr>

[Discuss Forum Source - SbKotale](https://discuss.erpnext.com/t/show-user-details-on-sales-invoice/8130/2)


