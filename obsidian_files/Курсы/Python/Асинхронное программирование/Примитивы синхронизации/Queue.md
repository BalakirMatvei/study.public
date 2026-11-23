Queue - потокобезопасная очередь, несколько потоков могут одновременно класть и забирать элементы и не нужны никакие замки.
```python
import queue

q = queue.Queue()

q.put(some_element)#добавить эл в очередь
print(q.get())#взять из очереди 
#вывод: some_elemen
```
****
Как устроены методы изнутри:
```python
self.mutex = threading.Lock() #один замок на все

self.not_empty = threading.Condition(self.mutex) #ждут потребители

self.not_full = threading.Condition(self.mutex) #ждут производители

self.all_tasks_done = threading.Condition(self.mutex) # ждёт join()

self.unfinished_tasks = 0 # счётчик незавершённых задач
```
****
Виды очередей:
- Queue - FIFO(first in first out)
- LifoQueue - LIFO(last in first out), стек
- PriorityQueue - сначала выдает наименьший элемент
****
Основные методы:
```python
q = queue.Queue(maxsize=n)#n <= 0 - без ограничений

q.put(item, block=True, timeout=None)
q.get(block=True, timeout=None)
q.put_nowait() # то же, что put(item, block=False)
q.get_nowait() #то же, что get(block=False)
```
`get()` - если очередь пуста, то поток блокируется до появления элемента.
`put()` - если задан `maxsize` и очередь заполнена, то поток блокируется до освобождения места.
****
С `timeout` или без `block` могут выбрасываться исключения:
```python
try:
	item = q.get(timeout=2)
except queue.Empty:
	print('За 2 секунды ничего не пришло')
	
try:
	q.put_nowait(elem)
except queue.Full:
	print("Очередь заполнена")
```
****
Ограниченная очередь(с помощью `maxsize`) дает обратное давление(`backpressure`): если производитель медленнее потребителя, то он автоматически замедляется на `put()`, а не копит большие объемы данных в памяти.
****
`task_done()` и `join()`
- Каждый `put()` увеличивает `unfinished_tasks`
- Потребитель после обработки элемента вызывает `task.done()`, что уменьшает счетчик.
- Когда счетчик достигает 0, просыпаются все, кто ждет на `join()`

Если вызвать `task_done()` чаще, чем было `put()`, будет `ValueError`.
Если забыть `task_done()`, `join()` зависнет навсегда. Поэтому вызов кладут в `finally`.
