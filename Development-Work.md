## 新しいファイル（.cpp）を追加する場合
Makefile.incのAPPL_CXXOBJSに`ソースファイル名.o \`を追加

## 新しいディレクトリを追加する場合
* Makefile.incのAPPL_DIRに `$(mkfile_path)/ディレクトリ名 \`  を追加
* Makefile.incのINCLUDESに `-I$(mkfile_path)/ディレクトリ名 \`  を追加