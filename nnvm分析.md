`mxnet/nnvm/src/c_api/c_api_graph.cc`

1, the relation between symbol and graph

```cpp
int NNGraphCreate(SymbolHandle symbol, GraphHandle *graph) {
  Graph* g = new Graph();
  API_BEGIN();
  g->outputs = static_cast<Symbol*>(symbol)->outputs;
  *graph = g;
  API_END_HANDLE_ERROR(delete g);
}
```
2. register operator. kernel也是作为一种通用attr注册进去的，

```cpp
// registeration of oeprators
// NOTE that the attr function can register any
// additional attributes to the operator
NNVM_REGISTER_OP(add)
.describe("add two inputs together")
.set_num_inputs(2)
.set_attr<OpKernel>("OpKernel<gpu>", AddKernel)
.include("ElementwiseOpAttr");
```

set_attr实际上调用了UpdateAttrMap：

有一个全局的OpManager，负责管理key：attr对，attr的类型为
```cpp
std::unordered_map<std::string, std::unique_ptr<any> > attr;
```

```cpp
// update attribute map
void Op::UpdateAttrMap(const std::string& key,
                       std::function<void(any*)> updater) {
  OpManager* mgr = OpManager::Global();
  std::lock_guard<std::recursive_mutex>(mgr->mutex);
  std::unique_ptr<any>& value = mgr->attr[key];
  if (value.get() == nullptr) value.reset(new any());
  if (updater != nullptr) updater(value.get());
}
```

graph由Node组成：
```cpp
 * \brief Node represents an operation in a computation graph.
```

Node中包含一个成员变量NodeAttrs,可以从NodeAttrs中获取到Op，而Op在注册的时候注册了一个AttriBute比如上边的`AddKernel`。于是和计算绑定在一起了。可以通过`string` ==> `OpKernel<gpu>` 找到这个对应的kernel。

3. 一个Node中包含多个NodeEntry：NodeEntry的定义为如下，NodeEntry代表一个output data。NodeEntry是Symbol和Graph之间沟通的桥梁。
```cpp
/*! \brief an entry that represents output data from a node */
struct NodeEntry {
  /*! \brief the source node of this data */
  NodePtr node;
  /*! \brief index of output from the source. */
  uint32_t index;
  /*!
   * \brief version of input Variable.
   *  This field can only be nonzero when this->node is a Variable node.
   *  version is increased by one each time a Variable get composed to a mutation Op.
   *  This information can be helpful to decide order of operations when sequence of mutation happens.
   */
  uint32_t version;
};
```

Symbol对外提供的操作自己的接口，基本都是在操作
```cpp
  /*! \brief output entries contained in the symbol */
  std::vector<NodeEntry> outputs;
```

例如：
```cpp
Symbol Symbol::CreateVariable(const std::string& name) {
  Symbol s;
  s.outputs.emplace_back(NodeEntry{CreateVariableNode(name), 0, 0});
  return s;
}
```