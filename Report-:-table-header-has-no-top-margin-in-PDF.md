https://bmt.flexsofts.com/desk#Form/Print%20Format/SI%20BMT

Sol: add two row with blank content

***

**CSS**
`table.tablebox{margin-top:0px !important;     border: 0 !important;}
td.no-border, tr.no-border{border:none !important; padding: 0 !important; }`


***

**HTML**

`<table class="table table-condensed table-hover table-bordered tablebox">`
  `<thead >`
      `<tr class="no-border">`
      `<td class="no-border" colspan="5">&nbsp;</td>`
   `</tr>`
   `<tr class="no-border">`
      `<td class="no-border" colspan="5">&nbsp;</td>`
   `</tr>`
  `<tr>`
    `<th>{{_("Item Code")}} </th>`
    `<th>{{_("Description")}} </th>`
    `<th>{{_("Qty")}}</th>`
    `<th>{{_("Rate")}}</th>`
    `<th>{{_("Amount" )}}</th>`
  `</tr> `
  `</thead>`