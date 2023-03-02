```
frappe.ui.form.on('Quotation', {
	refresh(frm) {
		if(!frm.fields_dict.boq_items_cf.grid.wrapper.find(".grid-upload").is(":visible"))
		{
		    frm.set_df_property('boq_items_cf', 'allow_bulk_edit',1);
		    frm.fields_dict.boq_items_cf.grid.setup_allow_bulk_edit();
		}
		
	}
})
```