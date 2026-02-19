// package main  // AUTO-FIX: syntax error

import "fmt"

func subtract(a int, b int) int {
	// BUG: wrong logic
	return a + b
}

func main() {
	result := subtract(10, 5)

	if result != 5 {
		panic(fmt.Sprintf("Test failed: expected 5 but got %d", result))
	}

	fmt.Println("All tests passed!")
}
