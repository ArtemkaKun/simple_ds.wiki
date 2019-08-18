![stack-image](https://habrastorage.org/webt/vu/pp/hs/vupphsidgppdcjzld_h6haiohv8.jpeg)

_Image source - [Основные структуры данных. Матчасть. Азы](https://habr.com/ru/post/422259/)_

For stack, I used List type from System.Collections.Generic. What Stack class can do?

* int Size() - return size of a stack

```c#
        public int Size()
        { 
            return size_of_stack;
        }
```
* bool isEmpty() - check if stack is empty

```c#
public bool isEmpty()    
        {
            if (size_of_stack == 0)
            {
                return true;
            }
            else
            {
                return false;
            }
        }
```
* T Peek() - return top element of a stack without removing it
```c#
public T Peek()
        {
            if (isEmpty())
            {
                throw new Exception("Cannot peek the top element. Stack is empty");
            }
            else
            {
                return stack_data[size_of_stack - 1];
            }
        }
```
* void Push(T new_item) - add new item on top of a stack (NOTE: top of a stack it is actually last element of a list)
```c#
public void Push(T new_item)
        {
            ++size_of_stack;
            stack_data.Add(new_item);
        }
```
* T Pop() - return top element of a stack and remove it
```c#
public T Pop()
        {
            if (this.isEmpty())
            {
                throw new Exception("Cannot pop the top element. Stack is empty");
            }
            else
            {
                var top_item = this.Peek();              
                stack_data.Remove(top_item);
                --size_of_stack;
                return top_item;
            }
        }
```
* Stack Reverse() - return stack with reversed elements order in a stack (turn a stack into a queue)
```c#
public Stack<T> Reverse()
        {
            Stack<T> reversed_stack = new Stack<T>();
            Stack<T> buffer_stack = new Stack<T>();

            buffer_stack = this.Copy();

            while (!buffer_stack.isEmpty())
            {
                reversed_stack.Push(buffer_stack.Pop());
            }

            return reversed_stack;
        }
```
* Stack Copy() - return a deep copy of a stack
```c#
public Stack<T> Copy()
        {
            Stack<T> copyed_stack = new Stack<T>();

            for (var element = 0; element < size_of_stack; ++element)
            {
                copyed_stack.Push(stack_data[element]);
            }

            return copyed_stack;
        }
```
* void Sort() - sort values in this stack (bubble sort) TODO(another alghorithm of sorting)!
```c#
public void Sort()
        {
            for (var step_by_each_symbol = size_of_stack - 1; step_by_each_symbol > 0; --step_by_each_symbol)
            {
                for (var one_symbol = 0; one_symbol < step_by_each_symbol; ++one_symbol)
                {
                    
                    if (Convert.ToInt32(stack_data[one_symbol]) > Convert.ToInt32(stack_data[one_symbol + 1]))
                    {
                        T buffer;

                        buffer = stack_data[one_symbol + 1];
                        stack_data[one_symbol + 1] = stack_data[one_symbol];
                        stack_data[one_symbol] = buffer;
                    }
                }
            }
        }
```