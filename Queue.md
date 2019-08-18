![queue-image](https://habrastorage.org/webt/vs/vz/d-/vsvzd-nhfbt8lgqygo_n6kevota.jpeg)

_Image source - [Основные структуры данных. Матчасть. Азы](https://habr.com/ru/post/422259/)_

For queue, I used List type from System.Collections.Generic. What Queue class can do?

* int Size() - return size of a queue

```c#
        public int Size()
        {
            return size_of_queue;
        }
```

* bool isEmpty() - check if queue is empty

```c#
        public bool isEmpty()
        {
            if (size_of_queue == 0)
            {
                return true;
            }
            else
            {
                return false;
            }
        }
```

* T Top() - return top element of a queue without removing it

```c#
        public T Top()
        {
            if (isEmpty())
            {
                throw new Exception("Cannot find firs element on queue. Queue is empty");
            }
            else
            {
                return queue_data[0];
            }
        }
```

* void Enqueue(T new_item) - add a new item on the end of a queue

```c#
        public void Enqueue(T new_item)
        {
            ++size_of_queue;
            queue_data.Add(new_item);
        }
```

* T Dequeue() - return top element of a queue and remove it

```c#
        public T Dequeue()
        {
            var top_item = Top();
            queue_data.Remove(top_item);
            --size_of_queue;
            return top_item;
        }
```

* void Reverse() - reverse elements order in a queue

```c#
        public void Reverse()
        {
            Queue<T> reversed_queue = new Queue<T>();
            Queue<T> buffer_queue = new Queue<T>();
            Stack<T> buffer_stack = new Stack<T>();

            buffer_queue = this.Copy();

            while (!buffer_queue.isEmpty())
            {
                buffer_stack.Push(buffer_queue.Dequeue());
            }

            this.Clear();
            while (!buffer_stack.isEmpty())
            {
                this.Enqueue(buffer_stack.Pop());
            }

        }
```

* void Reverse(int n) - reverse first n-elements in a queue

```c#
        public void Reverse(int n)
        {
            Queue<T> reversed_queue = new Queue<T>();
            Queue<T> buffer_queue = new Queue<T>();
            Stack<T> buffer_stack = new Stack<T>();

            buffer_queue = this.Copy();

            for (var item = 0; item < n; ++item)
            {
                buffer_stack.Push(buffer_queue.Dequeue());
            }

            this.Clear();
            while (!buffer_stack.isEmpty())
            {
                this.Enqueue(buffer_stack.Pop());
            }

            while (!buffer_queue.isEmpty())
            {
                this.Enqueue(buffer_queue.Dequeue());
            }
        }
```

* Queue Copy() - return a deep copy of a queue

```c#
        public Queue<T> Copy()
        {
            Queue<T> clone_queue = new Queue<T>();
            
            for (var element = 0; element < size_of_queue; ++element)
            {
                clone_queue.Enqueue(queue_data[element]);
            }

            return clone_queue;
        }
```

* void Sort() - sort values in this queue (bubble sort) TODO(another algorithm of sorting)!

```c#
        public void Sort()
        {
            for (var step_by_each_symbol = size_of_queue - 1; step_by_each_symbol > 0; --step_by_each_symbol)
            {
                for (var one_symbol = 0; one_symbol < step_by_each_symbol; ++one_symbol)
                {

                    if (Convert.ToInt32(queue_data[one_symbol]) > Convert.ToInt32(queue_data[one_symbol + 1]))
                    {
                        T buffer;

                        buffer = queue_data[one_symbol + 1];
                        queue_data[one_symbol + 1] = queue_data[one_symbol];
                        queue_data[one_symbol] = buffer;
                    }
                }
            }
        }
```

* void Clear() - clear a queue

```c#
        public void Clear()
        {
            queue_data.Clear();
            size_of_queue = 0;
        }
```
