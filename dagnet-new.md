```cpp
DAGNetBase::DAGNetBase(const NetDef& net_def, Workspace* ws)
    : NetBase(net_def, ws), operator_nodes_(net_def.op_size()), iter_(0) {
  std::map<string, int> blob_creator;
  std::map<string, std::set<int>> blob_readers;
  // Initialize the operators
  for (int idx = 0; idx < net_def.op_size(); ++idx) {
    // 1. 初始化operater.
    const OperatorDef& op_def = net_def.op(idx);
    operator_nodes_[idx].operator_ = CreateOperator(op_def, ws);
    // 2. 检查inputs. 设置parent，解决`read after write`的问题.
    auto checkInputs =
        [&](const google::protobuf::RepeatedPtrField<std::string>& inputs) {
          for (const string& input : inputs) {
              int parent = blob_creator[input];
              // 创建input的op是当前op的parent。
              operator_nodes_[idx].parents_.push_back(parent);
              // 当前op是创建input的op 的chirdren
              operator_nodes_[parent].children_.push_back(idx);
          }
          // 当前op需要读这个input.
          blob_readers[input].insert(idx);
          }
        };
    checkInputs(op_def.input());
    checkInputs(op_def.control_input());

    // 检查 outputs.
    for (const string& output : op_def.output()) {
      if (blob_creator.count(output) != 0) {
        // 解决`write after write`的问题(假设是顺序写).
        int waw_parent = blob_creator[output];
        operator_nodes_[idx].parents_.push_back(waw_parent);
        operator_nodes_[waw_parent].children_.push_back(idx);
      }
      // 解决`write after read`的问题 - we will assume that writes
      // should only occur after all previous reads are finished.
      for (const int war_parent : blob_readers[output]) {
        operator_nodes_[idx].parents_.push_back(war_parent);
        operator_nodes_[war_parent].children_.push_back(idx);
      }
    }
  }

  // 对每个node的parents_和children_做一些去重和排序的事儿。
  for (int i = 0; i < operator_nodes_.size(); ++i) {
    auto& node = operator_nodes_[i];
    auto& p = node.parents_;
    ...
    auto& c = node.children_;
    ...
  }

  // 生成执行的链表，方便并发执行。
  execution_chains_ =
      (FLAGS_caffe2_disable_chaining ? singleChains(operator_nodes_)
                                     : computeChains(operator_nodes_));

}
```