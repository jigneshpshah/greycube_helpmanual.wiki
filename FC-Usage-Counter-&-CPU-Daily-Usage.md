let's take an example:



Let's say the usage for your site on a day looks like this:

00:00 - 3:00 0

03:00 - 06:00 2

06:00 - 09:00 1

09:00 - 12:00 1

12:00 - 15:00 2

15:00 - 18:00 1

18:00 - 21:00 1

21:00 - 24:00 0



This is Request CPU Time grouped by 3 hour intervals. For e.g., your site consumed 2s from 12:00 - 15:00. This is what is shown in CPU Usage in Analytics tab.



Now, the Usage Counter shows the same data but it shows cumulative data which means it will show the total CPU time until a point. The same data above will be shown as:



00:00 - 3:00 0

03:00 - 06:00 2

06:00 - 09:00 3

09:00 - 12:00 4

12:00 - 15:00 6

15:00 - 18:00 7

18:00 - 21:00 8

21:00 - 24:00 8



Now, at the end of 12:00 - 15:00 the total cpu usage is 6s. By the end of the day the site usage is 8s.


