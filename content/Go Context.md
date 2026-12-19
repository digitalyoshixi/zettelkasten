---
tags:
  - programming
  - go
---
A way to:
- Set timeouts for function runs OR
- Pass specific data between functions
# Timeout Example
```go
import (
	"context"
	"time"
)

func openConnection(done chan bool) {
	// logic
}

func functionWithTimeout() {
	ctx, cancel := context.WithTimeout(context.Background(), 2*time.Minute);
	defer cancel();
	
	done := make(chan bool);
	go openConnection(done);
	
	select {
		case <- done:
			fmt.Println("successful connection")
		case <- ctx.Done():
			fmt.Println("connection timeout")
	}
}
```
# Data Passing Example
Often used for [[Middleware]]
```go
import (
	"context"
	"time"
)

func main(){
	ctx := context.WithValue(context.Background(), "username", "Alex")
	
	result := ctx.Value("username")
	if (result != nil){
		fmt.Println(result);
	}
}
```