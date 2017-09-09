# Coding Style Guidelines

## 2-SPACES!!! NO TABS!!!!
Let's not get into this argument, 2-spaces and no tabs whatsoever.

## Naming Conventions
1. API Functions
API function name convention is as follows: 

Library that function is part of, followed by what it does.
For example, when you want to read raw gyroscope data using the L3GD20H IMU:

`l3gd20hReadCooked(L3GD20HDriver* l3gd20h_drv_p, float axes[L3GD20H_AXES])`

2. Private static functions
When a function is private to a file, the naming convention is as follows:

`static return_type _function_foo(arg1, arg2);`

## Brackets
1. Brackets of a function are in their own line

```
int8_t libraryFunctionFoo(int8_t arg)
{
  /* do something */
}
```

2. For logic blocks, the first bracket is in-line with the logic statement

```
if(condition) {
  /* do something */
}
```