<pre>
<code>

{%- macro add_header(page_num, max_pages, doc, letter_head, no_letterhead) -%}
    {% if letter_head and not no_letterhead %}
    <div class="letter-head">{{ letter_head }}</div>
    {% endif %}
    {%- if doc.meta.is_submittable and doc.docstatus==2-%}
    <div class="alert alert-danger text-center">
        <h4 style="margin: 0px;">{{ _("CANCELLED") }}</h4></div>
    {%- endif -%}
    {% if max_pages > 1 %}
    <p class="text-right">{{ _("Page #{0} of {1}").format(page_num, max_pages) }}</p>
    {% endif %}
{%- endmacro -%}
{{ add_header(0,1,doc,letter_head, no_letterhead) }}

<table style=" width: 90%;  margin:0 auto; padding: 0; margin-bottom:10px; border: 0; margin-top: 10px; " class="table table-borderless table-condensed table-sp">

	<tr>
    <td style="text-align: right; border: 0;">{{doc.name}}</td>
    <td style="text-align: left; border: 0;"><b>Invoice Number:</b></td>
    <td style="text-align: right; border: 0;">{{doc.posting_date}}</td>
		<td style="text-align: left; border: 0;"><b>Invoice Date:</b></td>
	</tr>
	<tr>
    <td style="text-align: right; border: 0;" >{{doc.customer_name}}</td>
		<td style="text-align: left; border: 0;"><b>Customer Name:</b></td>
		<td style="text-align: right; border: 0;">{{doc.sales_partner}}</td>
    <td style="text-align: left; border: 0;"><b>Sales Partner:</b></td>
	</tr>
	<tr>
		<td style="text-align: right; border: 0;">{{doc.customer_code_cf}}</td>
    <td style="text-align: left; border: 0;"><b>Customer No:</b></td>
    <td style="text-align: right; border: 0;">{{doc.sales_partner_no_cf or ''}}</td>
    <td style="text-align: left; border: 0;"><b>Sales Partner No:</b></td>
	</tr>
	<tr>
    <td style="text-align: right; border: 0;">{{doc.tax_id or ''}}</td>
    <td style="text-align: left; border: 0;"><b>Tax No:</b></td>
    <td style="text-align: right; border: 0;">{{doc.invoice_type_cf}}</td>
    <td style="text-align: left; border: 0;"><b>Invoice Type:</b></td>
  </tr>
	
</table>
<br>
<table class="table table-condensed table-bordered" style="text-align: center;  margin:0 auto; padding: 0;">
  <thead>
  	<tr>
	   <th style="text-align: center;"> {{_("Total Before VAT")}}</th>
	   <th style="text-align: center;">  {{_("Tax Amount")}}</th>
	  <th style="text-align: center;">  {{_("Discount Amount")}}</th>
	 
	  <th style="text-align: center;">   {{_("Price")}}</th>
      <th style="text-align: center;">  {{_("QTY")}}</th>
      <th style="text-align: center;">  {{_("Description")}}</th>
      <th style="text-align: center;"> {{_("Item Code")}} </th>
    </tr>
  </thead>
  <tbody>
    {%- for row in doc.items -%}
    <tr>
      <td >{{row.get_formatted("base_net_amount")}} </td>
      <td >{{row.get_formatted("tax_amount")}} </td>
      <td > {{row.get_formatted("discount_amount")}} </td>
   
      <td >{{ row.get_formatted("base_price_list_rate", doc) }}</td>
      <td >{{ row.qty }}</td>
      <td>{{ row.description or '' }}</td>
      <td >{{ row.item_code }}</td>
    </tr>
    {%- endfor -%}
  </tbody>
    {% set pricelisttotal = [] %}
     {% set discounttotoal = [] %}
     
{% for item in doc.items %}
  {% if pricelisttotal.append(item.base_price_list_rate * item.qty) %}{% endif %}
    {% if discounttotoal.append(item.discount_amount * item.qty) %}{% endif %}
   
{% endfor %}
  <tfoot>
      <tr>
        <td style="text-align: center;">{{doc.base_net_total}} </td>
        <td style="text-align: center;">{{ doc.items|sum(attribute='tax_amount') }}</td>
        <td style="text-align: center;">{{ '%0.2f' | format(discounttotoal | sum) }} </td>
        <td style="text-align: center;">{{ '%0.2f' | format(pricelisttotal | sum) }}</td>
          <td style="text-align: center;">  </td>
        <td style="text-align: center;" colspan="4">{{_("Total")}}</td>
        
      </tr>
       <tr>
            <td style="text-align: center;"><b>{{ doc.items|sum(attribute='tax_amount') }} </b> </td>
            <td><b>{{_("VAT")}}</b></td>
            <td style="text-align: center;" colspan="7"> </td>
        </tr>
      <tr>
        <th style="text-align: center;">{{doc.grand_total}} </th>
        <td style="text-align: center;" colspan="8"> {{doc.in_words}} {{_(": Amount in Words")}} </td>
      </tr>
  </tfoot>
</table>

{% if doc.accounts_receivable_summary_cf %}
<div style="clear: both;">
  <table class="table " style="margin:10px 0; padding: 0;  display: inline-block;  ">
    <tbody style="display: inline-block;">
      <tr>
        
        <td colspan="9" style="text-align:left;border-top: 0;"> {{_("Customer Aging")}}  </td>
      </tr>
      <tr>
          <td colspan="9" style="text-align:left;border-top: 0;">{{ doc.accounts_receivable_summary_cf or '' }}</td>
      </tr>
     
      </tbody>
  </table>  
</div>
{% endif %}
<br>
<p style="text-align: right;">Terms and Conditions</p>
<p style="text-align: right;">{{doc.terms or ''}}</p>
<br>
<br>
<table class="table" style="margin:10px 0; padding: 0; ">
      <tr>
        
        <td style="text-align: left; border-top: 0;"> Customer Stamp </td>
        <td style="border-top: 0;">  </td>
        <td style="text-align: left; border-top: 0;"> Received By  </td>
        <td style="border-top: 0;">  </td>
        <td style="text-align: left; border-top: 0;"> Reviewed By  </td>
        <td style="border-top: 0;">  </td>
        <td style="text-align: left; border-top: 0;"> Prepared By  </td>

      </tr>
      <tr>
        <td style="text-align: left; border-top: 0;"> _____________ </td>
        <td style="border-top: 0;">  </td>
        <td style="text-align: left; border-top: 0;"> _____________  </td>
        <td style="border-top: 0;">  </td>
        <td style="text-align: left; border-top: 0;"> _____________  </td>
        <td style="border-top: 0;">  </td>
        <td style="text-align: left; border-top: 0;"> _____________  </td>
      </tr>
      
  </table>
{% if not no_letterhead and footer %}
    <div class="letter-head-footer" style="position: absolute; bottom: 0; left: 0; ">
        {{ footer }}
    </div>
    {% endif %}



</code>
</pre>