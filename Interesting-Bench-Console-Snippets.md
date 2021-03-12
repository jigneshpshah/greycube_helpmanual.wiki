#### To duplicate BOM without Operations

<pre>
<code>

for d in frappe.get_all("BOM", filters={"with_operations": 1}):
        doc = frappe.copy_doc(frappe.get_doc("BOM", d.name))
        doc.with_operations = 0
        doc.save()
        doc.submit()

frappe.db.commit()
</pre>
</code>


#### To create regional custom fields

<pre>
<code>
from erpnext.regional.united_arab_emirates.setup import setup
setup()
</pre>
</code>

#### To drop all unused custom fields
will delete obsolete column in db.. fields which have been deleted from doctype (or deleted custom fields in customize form)
<pre>
<code>

frappe.model.meta.trim_tables() 
frappe.db.commit()

</pre>
</code>
