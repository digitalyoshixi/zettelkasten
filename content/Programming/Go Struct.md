---
tags:
  - go
  - programming
aliases:
  - Go Anonymous Struct
  - Go Struct Pointers
---
```go
type Person struct {
  name string
  age int
  job string
  salary int
}
```
# Accessing/Creating Members
```go
var pers1 Person  
pers1.name = "Hege"  
pers1.age = 45

var pers2 := Person{
	name: "Alice",
	age : 30
}
```
# Anonymous Structs
One time structs, never used again.
```go
job := struct {
	title string
	salary int
} { 
	title : "software engineer",
	salary : 200
}

fmt.Println(job.title)
```
# Struct Pointers (Can be Used For Methods)
```go
func (e *Employee) updateName(newName string) {
	e.name = newName
}

employee1.updateName("daniel")
```
# Struct Tags
```go
type Employee struct {
	Name string `json:"name"`,
	age int `json:"age"`,
	isRemote bool `json:"isRemote"`
}
```
- Some tags for easier [[Go JSON]] serialization