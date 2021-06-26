### To exclude the don not include in total components from print format

<pre>
<code>
<table style="text-align: left; width: 100%;font-size: 11px;" border="0" cellpadding="0" cellspacing="0" class="table-bordered">
  <thead>
    <tr>
      <th><label>{{ _("Sr") }}</label></th>
      <th><label>{{ _("Component") }}</label></th>
      <th><label>{{ _("Amount") }}</label></th>
    </tr>
  </thead>
  <tbody>
    {%- for row in doc.earnings -%}
     {% if row.do_not_include_in_total == 0  %}
    <tr>
      <td style="width: 5%; text-align:left">{{ row.idx }}</td>
      <td style="width: 70%; text-align:left">{{ row.salary_component }}</td>
       <td style="width: 25%; text-align:left">{{ row.amount }} </td>
      </tr>
     {% endif %}
    {%- endfor -%}
  </tbody>
</table>
</pre>
</code>

Similarly can be done for deductions
<pre>
<code>
<table style="text-align: left; width: 100%;font-size: 11px;" border="0" cellpadding="0" cellspacing="0" class="table-bordered">
  <thead>
    <tr>
      <th><label>{{ _("Sr") }}</label></th>
      <th><label>{{ _("Component") }}</label></th>
      <th><label>{{ _("Amount") }}</label></th>
    </tr>
  </thead>
  <tbody>
    {%- for row in doc.deductions -%}
     {% if row.do_not_include_in_total == 0  %}
    <tr>
      <td style="width: 5%; text-align:left">{{ row.idx }}</td>
      <td style="width: 70%; text-align:left">{{ row.salary_component }}</td>
       <td style="width: 25%; text-align:left">{{ row.amount }} </td>
      </tr>
     {% endif %}
    {%- endfor -%}
  </tbody>
</table>
</pre>
</code>

