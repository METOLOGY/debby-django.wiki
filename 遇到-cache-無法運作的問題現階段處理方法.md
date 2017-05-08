因為內建的 cache 不能跨 process  
所以現在的處理方式是改成 uwsgi 只開一個 worker  
等到使用 memcached 和 redis 時再開4或8個workers  
[Ref](https://docs.djangoproject.com/en/1.10/topics/cache/#local-memory-caching)