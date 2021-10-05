### Context 
<pre><code>
context["joblist"] = frappe.get_list("Job Opening",["designation","location_cf","name","job_title","description","job_application_route","creation","planned_vacancies","application_end_date_cf"], filters={'status': ['=', "Open"]})
</pre></code>

### HTML
<pre><code>
<h1>Job Openings </h1>
<p>Join the dynamic team and build your career !</p>

{% for d in joblist %} 
<!-- Table -->

<!-- Table Header -->

<!-- Table Body Row -->
<tr>
Job Title : {{d.job_title}} <br>
City : {{d.location_cf or ''}}<br>
Designation: {{d.designation or ''}}<br>
 Posted On :  {{d.creation.strftime('%d %B, %Y') or ''}}<br>
<!-- If Application End Date exist -->
{%if d.application_end_date_cf %}
Apply By Date :{{  d.application_end_date_cf.strftime('%d %B, %Y') or ''}}  <br>
{%endif%}
 More  Details : <a href='{{d.name}}'> Know More </a><br>
 Apply Now : <a href='{{d.job_application_route}}?new=1&job_title={{d.name}}'> Apply Now </a>
 </tr>
{% endfor%}

</pre></code>