# 2018/9/4
注意区分字符串与对象的引用方式，是否加引号的问题。
** $('.data-form-table').append('<div id = "' + dataTableItem + '" ></div>');注意字符串加对象的混合引用，其中dataTableItem为对象；

**使用git时：同步远端与本地的代码时，遇到错误：fatal: remote origin already exists.
  先输入：git remote rm origin再同步
