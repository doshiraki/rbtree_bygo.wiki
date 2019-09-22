Welcome to the rbtree_bygo wiki!

```go
package main

import (
	"fmt"

	rb "github.com/doshiraki/rbtree_bygo"
	//rb "local.org/_works/skelton/rbtree"
)

func main() {
	p := [20]int{}
	tree := rb.NewTree(func(a, b int) bool {
		return p[a] < p[b]
	})
	for i := 0; i < len(p); i++ {
		p[i] = i
		tree.Add(i)
	}

	for cur := tree.End(rb.RBNodeLeft); cur.Node != nil; cur.Move(rb.RBNodeRight) {
		fmt.Println(p[cur.Node.Index])
	}

	for i := 0; i < len(p); i++ {
		tree.Delete(i)
		fmt.Println("delete ", p[i])
		for k := tree.End(rb.RBNodeLeft); k.Node != nil; k.Move(rb.RBNodeRight) {
			fmt.Print(" ", p[k.Node.Index])
		}
		fmt.Println()
		tree.Add(i)
		for k := tree.End(rb.RBNodeLeft); k.Node != nil; k.Move(rb.RBNodeRight) {
			fmt.Print(" ", p[k.Node.Index])
		}
		fmt.Println()

	}
	for i := 5; i < len(p); i++ {
		tree.Delete(i)
		fmt.Println("delete ", p[i])
		for k := tree.End(rb.RBNodeLeft); k.Node != nil; k.Move(rb.RBNodeRight) {
			fmt.Print(" ", p[k.Node.Index])
		}
		fmt.Println()
	}
	for i := 4; i >= 0; i-- {
		tree.Delete(i)
		fmt.Println("delete ", p[i])
		for k := tree.End(rb.RBNodeLeft); k.Node != nil; k.Move(rb.RBNodeRight) {
			fmt.Print(" ", p[k.Node.Index])
		}
		fmt.Println()
	}
}


```