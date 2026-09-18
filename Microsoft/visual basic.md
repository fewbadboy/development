# Visual basic

声明常量、变量或参数时未指定数据类型，则会自动指定 Variant 数据类型

单个前导空格后跟下划线表示下一行可以继续写代码

## 属性

```vb
' Cat class declaration
Static type = "Cat"
Public name
Public age
' 内部私有变量
Private category

Private cat

' Calling format: `cat = CatProperty(name, age, category)` 
' or `Set cat = CatProperty(name, age, category)`
Property Get CatProperty(cName, cAge, cCategory)
    cName = name
    cAge = age
    cCategory = category
    '返回值
    CatProperty = cat
End Property

' VBA 强制规定：Property Let（或 Set）的最后一个参数，专门用来接收等号右边的赋值
' Calling format: Set CatProperty(name, age) = category
Property Set CatProperty(name, age, category)
    name = name
    age = age
    category = category
End Property

' Calling format: CatProperty(name, age) = category
Property Let CatProperty(name, age, category)
    name = name
    age = age
    category = category
End Property
```

```vb
' Sub 执行操作但是不返回值
Sub DemoSub()
    ' 引用对象变量必须是 Variant 或 Object 类型
    Dim obj As Object ' 设置为 Nothing，直到使用 Set 语句时才会分配内存
    Dim cat As Cat
    Dim CanBuyHouse As Boolean

    House 99800, 43100 
    ' 命名参数传递
    ' House price:=99800, wage:=43100' 
    Call House(380950, 49500)
    ' 返回值
    CanBuyHouse = House(380950, 49500)

    cat = New Cat
    cat.CatProperty "Kitty", 1, "Cat"

End Sub

' 可选参数
Function House(price As Single, wage As Single, Optional country As String = "US")
    If 2.5 * wage >= price Then
        MsgBox "You can buy the house."
        House = True
    Else
        MsgBox "You cannot buy the house."
        House = False
    End If

    ' 确认 country 是否为空
    If IsMissing(country) Then
        country = "US"
    End If
End Function

Function Person(ParamArray params() As Variant)
    Dim intI As Integer
    Dim num As Integer

    For intI = 1 to 5
        MsgBox params(intI)
    Next intI

    Do Until num = 5 ' while num < 5
        num = num + 1
        MsgBox params(num)
    Loop

    For Each strParam In params
        MsgBox strParam
    Next

    Select case params(1)
        Case "Cat"
            MsgBox "You are a cat."
        Case "Dog"
            MsgBox "You are a dog."
        Case Else
            MsgBox "You are a person."
    End Select
End Function

Function Add(a, b)
    Add = a + b
End Function
```
