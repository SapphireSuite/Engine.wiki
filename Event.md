The **Event** class provides a **C#-like event** implementation with three simple steps.

# How to use

## Creation
Create an event with **signature** _R(Args...)_ such as:
- _R_ as return type.
- _Args..._ as parameters.
```cpp
Event<void(int)> e
```

## Add/Remove binding functions
### Static function
```cpp
void Foo(int _i);

struct A
{
    static void Foo(int _i);
};

e += Foo;
e.Add(&A::Foo);

e.Remove(Foo);
e -= &A::Foo;
```

### Member function
```cpp
struct B
{
    void Foo(int _i);
}

B b;
e.Add(&b, &B::Foo);
e.Remove(&b, &B::Foo);
```

### Lambda function
/!\ Lambda with **capture** parameters are **not supported**.
```cpp
auto lambda = [](int _i){ ++i; }

e += lambda;
e -= lambda;
```

### Function with return value.
Add optional result handle on binding.
```cpp
int Double(int _i) { return _i * 2; }

Event<int(int)> e;

int res;
e.Add(Double, &res) // optional result handle.
```

## Execution
```cpp
e.Execute(8);
e(8);

// Optional output vector (append results).
std::vector<int> res;
e.Execute(res, 8);
```

# Details
- Files:
  - [Event.hpp](https://github.com/SapphireSuite/Engine/blob/main/Include/SA/Core/Types/Variadics/Event.hpp)
  - [Event.inl](https://github.com/SapphireSuite/Engine/blob/main/Include/SA/Core/Types/Variadics/Event.inl)
- [Documentation]()
- [Unit Tests](https://github.com/SapphireSuite/Engine/blob/main/Tests/UnitTests/Core/Types/EventTests.cpp)