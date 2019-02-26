https://discuss.erpnext.com/t/solved-how-do-i-turn-off-new-updates-are-available-pop-up-window-proven-not-to-be-admin-only/46000/20

Comment the following line.

“frappe.utils.change_log.check_for_update” in frappe hook
this.show_update_available(); in desk.js

https://github.com/frappe/frappe/blob/master/frappe/hooks.py#L182

https://github.com/frappe/frappe/blob/master/frappe/public/js/frappe/desk.js#L81