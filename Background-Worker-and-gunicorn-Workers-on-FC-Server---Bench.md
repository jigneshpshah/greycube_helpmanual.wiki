Default :
2 BG workers
2 Gunicorn workers <br>

<p>
There’s no specific limit set by us as such. But we can scale up the workers as long as much as the RAM allows.
We just follow a unwritten rule of thumb to not cross 48 guicorn and 24 bg workers. No one has needed or used soo many so far. The more idle workers the more useless ram.
</p>