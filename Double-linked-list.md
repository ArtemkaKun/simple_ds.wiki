![linkedlist-image](https://habrastorage.org/webt/ai/tc/0c/aitc0cr61ubeesbbvhicyx5xp3o.jpeg)

_Image source - [Основные структуры данных. Матчасть. Азы](https://habr.com/ru/post/422259/)_


For a double linked list, I used List type from System.Collections.Generic. What DoubleLinkedList class can do?

int Size() - return size of a linked list

```c#
        public int Size()
        {
            return size_of_list;
        }
```

bool isEmpty() - check if linked list is empty

```c#
        public bool isEmpty()
        {
            if (Size() == 0)
            {
                return true;
            }
            else
            {
                return false;
            }
        }
```

T PeekHead() - return head element of a linked list without removing it

```c#
        public T PeekHead()
        {
            if (!isEmpty())
            {

                return head.get_node_data();
            }
            else
            {
                throw new Exception("Cannot peek head. Stack is empty!");
            }
        }
```

T PeekTail() - return tail element of a linked list without removing it

```c#
        public T PeekTail()
        {
            if (!isEmpty())
            {
                return tail.get_node_data();
            }
            else
            {
                throw new Exception("Cannot peek tail. Stack is empty!");
            }
        }
```

T GetElementFromStart(int id) - return n-element from start of a linked list without removing it

```c#
public T GetElementFromStart(int id)
        {
            var item = head;
            for (var elem = 0; elem < id - 1; ++elem)
            {
                item = item.get_next_node();
            }

            return item.get_node_data();
        }
```

T GetElementFromBack(int id) - return n-element from the back of a linked list without removing it

```c#
        public T GetElementFromBack(int id)
        {
            var item = tail;
            for (var elem = 0; elem < id - 1; ++elem)
            {
                item = item.get_previous_node();
            }

            return item.get_node_data();
        }
```

void PushBack(T item) - add a new item on the end of a linked list

```c#
        public void PushBack(T item)
        {
            
            if (head == null)
            {
                list_data.Add(new DoubleNode<T>(item, null, null));
                ++size_of_list;
                head = list_data[0];
                tail = list_data[0];
            }
            else
            {
                list_data.Add(new DoubleNode<T>(item, null, list_data[size_of_list - 1]));
                ++size_of_list;
                tail.set_next_node(list_data[size_of_list - 1]);
                tail = list_data[size_of_list - 1];
            }
        }
```

void PushStart(T item) - add a new item on the end of a linked list (but move the head pointer on it)

```c#
        public void PushStart(T item)
        {
            ++size_of_list;
            list_data.Add(new DoubleNode<T>(item, head, null));
            head = list_data[size_of_list - 1];
        }
```

T RemoveHead() - return value of a head element of a linked list and remove it

```c#
        public T RemoveHead()
        {
            if (!isEmpty())
            {
                var value = PeekHead();
                head = head.get_next_node();
                --size_of_list;
                return value;
            }
            else
            {
                throw new Exception("Cannot remove head. List is empty!");
            }
        }
```

T RemoveTail() - return value of a tail element of a linked list and remove it

```c#
        public T RemoveTail()
        {
            if (!isEmpty())
            {
                var value = PeekTail();
                tail = tail.get_previous_node();
                --size_of_list;
                return value;
            }
            else
            {
                throw new Exception("Cannot remove tail. List is empty!");
            }
        }
```

T RemoveElementFromStart(int id) - return n-element from start of a linked list and remove it

```c#
        public T RemoveElementFromStart(int id)
        {
            var item = head;

            for (var elem = 0; elem < id - 1; ++elem)
            {
                item = item.get_next_node();
            }

            var value = item.get_node_data();
            item.get_previous_node().set_next_node(item.get_next_node());
            item.set_next_node(null);
            --size_of_list;

            return value;
        }
```

T RemoveElementFromBack(int id) - return n-element from back of a linked list and remove it

```c#
        public T RemoveElementFromBack(int id)
        {
            var item = tail;

            for (var elem = 0; elem < id - 1; ++elem)
            {
                item = item.get_previous_node();
            }

            var value = item.get_node_data();
            item.get_previous_node().set_next_node(item.get_next_node());
            item.set_next_node(null);
            --size_of_list;

            return value;
        }
```

void Reverse() - reverse elements order in a linked list

```c#
        public void Reverse()
        {
            LinkedList<T> buffer_list = new LinkedList<T>();

            buffer_list = this.Copy();

            this.Clear();
            while (!buffer_list.isEmpty())
            {
                this.PushStart(buffer_list.RemoveHead());
            }
        }
```

DoubleLinkedList Copy() - return a deep copy of a linked list

```c#
        public LinkedList<T> Copy()
        {
            LinkedList<T> copyed_list = new LinkedList<T>();

            for (var element = 0; element < size_of_list; ++element)
            {
                copyed_list.PushBack(list_data[element].get_node_data());
            }

            return copyed_list;
        }
```
void Sort() - sort values in this linked (bubble sort) TODO(another algorithm of sorting)!

```c#
        public void Sort()
        {
            for (var step_by_each_node = size_of_list - 1; step_by_each_node > 0; --step_by_each_node)
            {
                for (var one_node = 0; one_node < step_by_each_node; ++one_node)
                {

                    if (Convert.ToInt32(list_data[one_node].get_node_data()) > Convert.ToInt32(list_data[one_node + 
                    1].get_node_data()))
                    {
                        T buffer;

                        buffer = list_data[one_node + 1].get_node_data();
                        list_data[one_node + 1].set_node_data(list_data[one_node].get_node_data());
                        list_data[one_node].set_node_data(buffer);
                    }
                }
            }
        }
```

void Clear() - clear a linked list

```c#
        public void Clear()
        {
            size_of_list = 0;
            list_data.Clear();
            head = null;
            tail = null;
        }
```

DoubleNode class, that represents a node in a double linked list

```c#
public DoubleNode(T value, DoubleNode<T> next_elem, DoubleNode<T> previous_elem)
        {
            node_data = value;
            next_node = next_elem;
            previous_node = previous_elem;
        }

        public T get_node_data()
        {
            return node_data;
        }

        public DoubleNode<T> get_next_node()
        {
            return next_node;
        }

        public DoubleNode<T> get_previous_node()
        {
            return previous_node;
        }

        public void set_node_data(T value)
        {
            node_data = value;
        }

        public void set_next_node(DoubleNode<T> node)
        {
            next_node = node;
        }

        public void set_previous_node(DoubleNode<T> node)
        {
            previous_node = node;
        }
    }
```