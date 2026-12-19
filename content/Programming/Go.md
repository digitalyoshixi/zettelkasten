---
banner: "[[Go-20250203013235532.webp]]"
tags:
  - programming
  - go
aliases:
  - Golang
---
A high-performance language designed to be used for a website's backend.
# Concepts
- [[Go Functions]]
- [[Go Variables]]
- [[Go Pointers]]
- [[Go Constants]]
- [[Go Datatypes]]
- [[Go Arrays]]
- [[Go Slices]]
- [[Go Libraries]]
	- [[Go string]]
	- [[Go fmt]]
- [[Go copy]]
- [[Go len]]
- [[Go cap]]
- [[Go Conditional Statements]]
- [[Go Switch Statement]]
- [[Go For Loop]]
- [[Go Struct]]
- [[Go Map]]
- [[Go JSON]]
- [[Go CORS]]
- [[Goroutine]]
- [[Go Log]]
- [[Go OS]]
- [[Garble]]
- [[Go Export]]
- [[Go Mutex]]
- [[Go iota]]
- [[Go Context]]
- [[Go Defer]]
# Guides
- [[Go Read File]]
- [[Go HTTP Server]]
- [[Go HTML Templating]]
- [[Go Base64 Encode String]]
- [[Go Open SQL Database]]
- [[Go bcrypt Hashing]]
# Initialize Module
```
go mod init mymodule
```
# Adding Module
```
go get filepath
```
# Boilerplate
```go
package main
import (
	"fmt"
	"encoding/json"
)

func main(){
	fmt.Println("I hope i get the job!");
}
```
# Running
```
go run main.go
```