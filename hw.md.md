### 編譯器加上 do ... while 語法的程式碼
```
void dowhile() {
  int DoWhileBegin = nextLabel();
  int DoWhileEnd = nextLabel();  
  emit("(L%d)\n", DoWhileBegin);
  skip("do");
  STMT();
  skip("while");
  skip("(");
  int e = E();
  emit("if not t%d goto L%d\n", e, DoWhileEnd);
  skip(")");
  skip(";");
  emit("goto L%d\n", DoWhileBegin);
  emit("(L%d)\n", DoWhileEnd);
}
```