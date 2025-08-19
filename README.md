# Go使用说明
> 查询版本: `go version`
## 新建Go项目
1. 在指定目录中新建文件夹，此文件夹要与github中项目同名
2. 初始化项目: `go mod init github仓库路径` （此处推荐用github仓库路径，如: `github.com/用户名/仓库名`）
3. 在vscode中打开该目录(在当前目录中执行: `code .`)
## 新建第一个Go文件
1. 在vscode中新建文件`main.go`
2. go文件布局，开头先导入包`import 包名`，而对于**入口项目文件则需导入固定的包`package main`**
3. 在入口项目文件中创建入口函数`func main(){fmt.Println("Hello world")}`
4. 在终端执行: `go run .` 即可执行当前目录下的入口项目文件中的入口函数
## Go项目目录结构
```
go-get-started/
├── main.go         # 程序入口（启动HTTP服务）
├── handler/        # 路由处理函数（处理HTTP请求/业务逻辑）
│   └── index.go
├── model/          # 数据模型（定义结构体）
│   └── user.go
├── store/          # 数据存储（内存/数据库操作）
│   └── memory.go
└── go.mod          # 依赖管理
```
## Go语法
- **函数内**定义变量 `a := 1` Go会自动推导变量类型并进行赋值 or `var a = 1`
    Tip: 函数外(全局变量)定义变量必须要用后一种方法
- 定义变量而不初始化赋值 `var b int` `var c float32`
- 基本数据类型 `int整型 float32/64浮点型 complex64/128复数 bool布尔 string字符串` 可用`fmt.Printf("%T, a)` 来输出变量类型
- 分支结构
```go
    if a > 10 {
        fmt.Println("a > 10")
    } else if a > 5 {
        fmt.Println("a > 5")
    } else {
        fmt.Println("a <= 5")
    }

    Tip: 分支中可定义临时变量，但仅在满足当前条件的if分支中生效，else语块中不可用
    if b:=2; a > 10 {
        fmt.Println("a > 10")
    } else if b:=2; a > 5 {
        fmt.Println("a > 5")
    } else {
        fmt.Println("a <= 5")
    }

    支持switch语句，且只会执行满足条件的那一个case，因此不需要break
    switch a {
        case 1:
        fmt.Println("a = 1")
        case 2:
        fmt.Println("a = 2")
        default:
        fmt.Println(a)
    }
```
- 循环结构
```go
 Tip: Go语言只有for循环一种结构
    for i := 1; i < 5; i++ {
        fmt.Prtinln(i)
    }

    若只使用第二部分（循环结束判断条件）则可简化为
    for i < 5 {
        fmt.Prtinln(i)
        i++
    }
```
- 函数定义
```go
    func 函数名(变量名1 类型, 变量名2 类型) 返回值类型 {
        return 返回值
    }
    
    func sum(a int, b int) int {
        return a + b
    }

    Tip: 若无需返回值，则不写返回值类型；若函数参数类型均一致，则可只在最后一个参数中写明类型，如 `func sum(a, b, c int) int {}`

    函数可以返回多个值: 返回值类型中用小括号包住即可
    func test(a int, b int) (int, int) {
        return b, a
    }
```
- 数组定义
```go
    不可变长度数组
    a := [5]int{1, 2, 3, 4, 5}

    可变长度数组 Slice创建与添加元素
    a := make([]slice类型名, slice长度) ===> a := ([]int, 0)
    a = append(a, 1, 2, 3, 4) // 用于向切片末尾添加元素，返回一个新的切片
    Slice字面值创建
    a := []int{1, 2, 3, 4}
    // 可以添加另一个切片的所有元素（用...展开）
    b := []int{5, 6}
    a = append(a, b...)    // 现在a是[1,2,3,4,5,6]，长度6，容量8（自动扩容）
    修改元素
    a[0] = 5
```
- Map键值对定义
```go
    定义方法1:
    map[KEY类型]VALUE类型{
        KEY1: VALUE1,
        KEY2: VALUE2
    }

    m := map[string]int{
        "a": 1,
        "b": 2
    }

    定义方法2:
    m := make(map[KEY类型]VALUE类型)
    m[KEY1] = VALUE1
    m[KEY2] = VALUE2

    m := make(map[string]int) // 无需初始化
    m["a"] = 1
    m["b"] = 2
```
- 结构体
```go
    type 结构体名称 struct {
        X int
        Y int
    }

    type Point struct {
        X int
        Y int
    }

    初始化: 结构体名称{val1, val2, ...} ===> Point{1, 2}

    结构体添加方法
    func (p 结构体名称) 方法名(变量名 类型名){}

    func (p *Point) SetPoint(a, b int){
        p.X = 3
        p.Y = 1
    }
    显然，控制函数为值传递还是引用传递需要在类型名上加*指针
    Tip: 方法必须定义在结构的外部，不能在结构体内部定义；结构体及其方法均在main方法外定义

    接口定义
    为结构体规定一组必须要实现的方法，实现多态特性
    定义接口
    type 接口名 interface {
        方法名1(参数列表) 返回值列表
        方法名2(参数列表) 返回值列表
        // 可以定义多个方法
    }
    实现接口中某个方法
    func (r 结构体名称) 方法名() {
        // 实现细节
    }

    type Shape interface {
        Area() float64
    }
    type Rectangle struct {
        Width  float64
        Height float64
    }
    func (r Rectangle) Area() float64 {
        return r.Width * r.Height
    }
    type Circle struct {
        Radius float64
    }
    func (c Circle) Area() float64 {
        return 3.14 * c.Radius * c.Radius
    }
```
- 指针 与C/C++用法一致
- 线程
```go
    新建线程
    go 函数名(参数列表)

    并发 Channels管道处理同步并发问题，实现多线程之间的通信
    新建管道
    ch := make(chan string) ===> make(chan 需发送/接收数据的数据类型)
    接收管道数据 <- 像C++数据流一样理解即可 (cout << data)
    ch <- 数据
    发送管道数据
    数据 <- ch
```
## 项目开发流程
核心功能开发（分模块实现）

按 "数据模型model→存储层store→处理层handler→入口main" 的顺序开发，逐步迭代。

### 1. 定义数据模型
```go
package model

// Todo 定义Todo的数据结构
type Todo struct {
    ID     int    `json:"id"`      // 唯一标识
    Title  string `json:"title"`   // 任务标题
    Done   bool   `json:"done"`    // 是否完成
}

// Tip: 第三列内容为指定结构体字段与 JSON 键名的映射关系
package main

import (
    "encoding/json"
    "fmt"
)

type Todo struct {
    ID    int    `json:"id"`
    Title string `json:"title"`
    Done  bool   `json:"done"`
}

func main() {
    // 创建结构体实例
    todo := Todo{
        ID:    1,
        Title: "学习JSON标签",
        Done:  false,
    }

    // 序列化为JSON
    data, _ := json.Marshal(todo)
    fmt.Println(string(data)) 
    // output >> {"id":1,"title":"学习JSON标签","done":false}
}
```

### 2. 实现存储层
负责数据的增删改查，后续可替换为数据库
```go
package store

import (
    "github.com/yourname/todo-api/model"
    "sync"
)

// MemoryStore 基于内存的Todo存储
type MemoryStore struct {
    todos []model.Todo
    mu    sync.Mutex // 保证并发安全（多线程操作时加锁）
    nextID int
}

// NewMemoryStore 创建一个新的内存存储实例
func NewMemoryStore() *MemoryStore {
    return &MemoryStore{
        todos:  []model.Todo{},
        nextID: 1, // 初始ID从1开始
    }
}

// Create 新增Todo
func (s *MemoryStore) Create(todo model.Todo) model.Todo {
    s.mu.Lock()
    defer s.mu.Unlock()

    todo.ID = s.nextID
    s.nextID++
    s.todos = append(s.todos, todo)
    return todo
}

// List 查询所有Todo
func (s *MemoryStore) List() []model.Todo {
    s.mu.Lock()
    defer s.mu.Unlock()

    // 返回副本，避免外部修改内部切片
    res := make([]model.Todo, len(s.todos))
    copy(res, s.todos)
    return res
}

// GetByID 按ID查询单个Todo
func (s *MemoryStore) GetByID(id int) (model.Todo, bool) {
    s.mu.Lock()
    defer s.mu.Unlock()

    for _, t := range s.todos {
        if t.ID == id {
            return t, true
        }
    }
    return model.Todo{}, false
}

// Update 更新Todo（仅更新done状态）
func (s *MemoryStore) Update(id int, done bool) (model.Todo, bool) {
    s.mu.Lock()
    defer s.mu.Unlock()

    for i, t := range s.todos {
        if t.ID == id {
            s.todos[i].Done = done
            return s.todos[i], true
        }
    }
    return model.Todo{}, false
}

// Delete 按ID删除Todo
func (s *MemoryStore) Delete(id int) bool {
    s.mu.Lock()
    defer s.mu.Unlock()

    for i, t := range s.todos {
        if t.ID == id {
            // 从切片中删除元素（保留前i个和i+1之后的）
            s.todos = append(s.todos[:i], s.todos[i+1:]...)
            return true
        }
    }
    return false
}
```
### 3. 实现HTTP处理函数/业务逻辑
处理 HTTP 请求，解析参数，调用存储层，返回响应
```go
package handler

import (
    "encoding/json"
    "net/http"
    "strconv"
    "github.com/yourname/todo-api/model"
    "github.com/yourname/todo-api/store"
)

// TodoHandler 持有存储实例，用于处理请求
type TodoHandler struct {
    store *store.MemoryStore
}

// NewTodoHandler 创建处理函数实例
func NewTodoHandler(s *store.MemoryStore) *TodoHandler {
    return &TodoHandler{store: s}
}

// CreateTodo 处理新增Todo的POST请求
func (h *TodoHandler) CreateTodo(w http.ResponseWriter, r *http.Request) {
    var todo model.Todo
    // 解析请求体JSON到todo
    if err := json.NewDecoder(r.Body).Decode(&todo); err != nil {
        http.Error(w, "无效的请求体", http.StatusBadRequest)
        return
    }

    // 调用存储层创建Todo
    created := h.store.Create(todo)

    // 返回创建的Todo（状态码201 Created）
    w.Header().Set("Content-Type", "application/json")
    w.WriteHeader(http.StatusCreated)
    json.NewEncoder(w).Encode(created)
}

// ListTodos 处理查询所有Todo的GET请求
func (h *TodoHandler) ListTodos(w http.ResponseWriter, r *http.Request) {
    todos := h.store.List()
    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(todos)
}

// GetTodo 处理查询单个Todo的GET请求（/todos/{id}）
func (h *TodoHandler) GetTodo(w http.ResponseWriter, r *http.Request) {
    // 从URL路径中解析id（如：/todos/1 → id=1）
    idStr := r.PathValue("id") // Go 1.22+ 支持PathValue，旧版本用mux包
    id, err := strconv.Atoi(idStr)
    if err != nil {
        http.Error(w, "无效的ID", http.StatusBadRequest)
        return
    }

    todo, exists := h.store.GetByID(id)
    if !exists {
        http.Error(w, "Todo不存在", http.StatusNotFound)
        return
    }

    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(todo)
}

// UpdateTodo 处理更新Todo的PUT请求
func (h *TodoHandler) UpdateTodo(w http.ResponseWriter, r *http.Request) {
    idStr := r.PathValue("id")
    id, err := strconv.Atoi(idStr)
    if err != nil {
        http.Error(w, "无效的ID", http.StatusBadRequest)
        return
    }

    // 只需要解析done字段
    var update struct{ Done bool }
    if err := json.NewDecoder(r.Body).Decode(&update); err != nil {
        http.Error(w, "无效的请求体", http.StatusBadRequest)
        return
    }

    todo, exists := h.store.Update(id, update.Done)
    if !exists {
        http.Error(w, "Todo不存在", http.StatusNotFound)
        return
    }

    w.Header().Set("Content-Type", "application/json")
    json.NewEncoder(w).Encode(todo)
}

// DeleteTodo 处理删除Todo的DELETE请求
func (h *TodoHandler) DeleteTodo(w http.ResponseWriter, r *http.Request) {
    idStr := r.PathValue("id")
    id, err := strconv.Atoi(idStr)
    if err != nil {
        http.Error(w, "无效的ID", http.StatusBadRequest)
        return
    }

    if !h.store.Delete(id) {
        http.Error(w, "Todo不存在", http.StatusNotFound)
        return
    }

    // 删除成功返回204 No Content
    w.WriteHeader(http.StatusNoContent)
}
```
### 4. 程序入口(main.go)
注册路由，启动 HTTP 服务
```go
package main

import (
    "log"
    "net/http"
    "github.com/yourname/todo-api/handler"
    "github.com/yourname/todo-api/store"
)

func main() {
    // 初始化存储和处理器
    memStore := store.NewMemoryStore()
    todoHandler := handler.NewTodoHandler(memStore)

    // 注册路由
    mux := http.NewServeMux()
    mux.HandleFunc("POST /todos", todoHandler.CreateTodo)
    mux.HandleFunc("GET /todos", todoHandler.ListTodos)
    mux.HandleFunc("GET /todos/{id}", todoHandler.GetTodo)
    mux.HandleFunc("PUT /todos/{id}", todoHandler.UpdateTodo)
    mux.HandleFunc("DELETE /todos/{id}", todoHandler.DeleteTodo)

    // 启动服务
    log.Println("服务启动在 :8080 端口")
    log.Fatal(http.ListenAndServe(":8080", mux))
}
```
### 5. 运行测试
`go test ./store -v  # 运行store包的测试`
```shell
# 直接运行
go run main.go

# 用curl测试接口（或Postman）
# 新增Todo
curl -X POST -H "Content-Type: application/json" -d '{"title":"学习Go项目开发","done":false}' http://localhost:8080/todos

# 查询所有Todo
curl http://localhost:8080/todos
```