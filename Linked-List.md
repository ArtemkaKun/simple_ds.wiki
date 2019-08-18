![linkedlist-image](https://habrastorage.org/webt/ai/tc/0c/aitc0cr61ubeesbbvhicyx5xp3o.jpeg)

_Image source - [Основные структуры данных. Матчасть. Азы](https://habr.com/ru/post/422259/)_

For a linked list I used List type from System.Collections.Generic. What LinkedList class can do?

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
            if (size_of_list == 0)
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
            return head.Data();           
        }
```

T GetElement(int n) - return n-element of a linked list without removing it

```c#
        public T GetElement(int id)
        {
            var item = head;
            for (var elem = 0; elem < id - 1; ++elem)
            {
                item = item.getNext();
            }

            return item.Data();
        }
```

void PushBack(T item) - add a new item on the end of a linked list

```c#
        public void PushBack(T item)
        {
            ++size_of_list;
            if (head == null)
            {
                list_data.Add(new Node<T>(item, null));
                head = list_data[0];
                tail = list_data[0];
            }
            else
            {
                list_data.Add(new Node<T>(item, null));
                tail.setNext(list_data[size_of_list - 1]);
                tail = list_data[size_of_list - 1];
            }
        }
```

void PushStart(T item) - add a new item on the end of a linked list (but move the head pointer on it)

```c#
        public void PushStart(T item)
        {
            ++size_of_list;
            list_data.Add(new Node<T>(item, head));
            head = list_data[size_of_list - 1];
        }
```

T RemoveHead() - return value of a head element of a linked list and remove it

```c#
        public T RemoveHead()
        {
            if (!isEmpty())
            {
                var value = head.Data();
                head = head.getNext();
                --size_of_list;
                return value;
            }
            else
            {
                throw new Exception("Cannot remove head. List is empty!");
            }
        }
```

T RemoveElement(int n) - return value of an n-element of a linked list and remove it

```c#
        public T RemoveElement(int id)
        {
            var item = head;
            var previous_item = head;

            for (var elem = 0; elem < id - 1; ++elem)
            {
                previous_item = item;
                item = item.getNext();
            }

            previous_item.setNext(item.getNext());
            var value = item.Data();
            item.setNext(null);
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

LinkedList Copy() - return a deep copy of a linked list

```c#
        public LinkedList<T> Copy()
        {
            LinkedList<T> copyed_list = new LinkedList<T>();

            for (var element = 0; element < size_of_list; ++element)
            {
                copyed_list.PushBack(list_data[element].Data());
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

                    if (Convert.ToInt32(list_data[one_node].Data()) > Convert.ToInt32(list_data[one_node + 1].Data()))
                    {
                        T buffer;

                        buffer = list_data[one_node + 1].Data();
                        list_data[one_node + 1].setData(list_data[one_node].Data());
                        list_data[one_node].setData(buffer);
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

Node class, that represents one node in a linked list

```c#
class Node <T>
    {
        private T node_data;
        private Node<T> next_node;

        public Node(T value, Node<T> next_elem)
        {
            node_data = value;
            next_node = next_elem;
        }

        public void setNext(Node<T> next_elem)
        {
            next_node = next_elem;
        }

        public Node<T> getNext()
        {
            return next_node;
        }

        public T Data()
        {
            return node_data;
        }

        public void setData(T value)
        {
            node_data = value;
        }
    }
```