Hello, everyone.

In the recent update, we focused on improving the UI and expanding the simulator.

As for the UI, I implemented the "update" command, which makes it easier to update the library.
I've simplified the structure of the library. The modules are bundled into four, and they're (1) STD, (2) FEM, (3) SIM, and (4) OBJ.

Users only need to USE the minimum modules they need.
The STD in (1) implements basic linear algebraic and analytical calculations.
The FEM in (2) is the package you need for finite element analysis.
The SIM in (3) is the package required for multiphysics analysis and
OBJ in (4) is the highest-order class and represents objects such as seeds, leaves, soil, and soybeans.

In order to use such a library, the only way to use it now is to have people read the source code, but with a little more time, I'll document it.

If you want to use your own classes, save them as ".f90" format in the "addon" directory. Then you can compile it from the command line and link it to the library.
I'll see you later. Have fun!

やあ、みなさん。

最近のアップデートでは、UIの利便性向上と、とシミュレータの拡充に焦点を当てたよ。

UIについては、「update」コマンドを実装したことで、ライブラリのアップデートを容易にしたよ。
ライブラリの構造をシンプルにしたよ。モジュールは４つに束ねられていて、それらは(1) std, (2) fem, (3) sim, (4) objだよ。

ユーザーは、最低限必要なモジュールだけをuseしてくれればいいんだ。
(1)のstdは、基本的な線形代数的、解析的計算を実装しているよ。
(2)のfemは、有限要素法解析に必要なパッケージだよ。
(3)のsimは、マルチフィジクス解析に必要なパッケージで、
(4)のobjは、最も高次なクラスで、種子、葉、土、ダイズといったオブジェクトを表現するよ。
こうしたライブラリを使うためには、今の所ソースコードを読んでもらうしかないけど、もう少し時間を頂ければドキュメントを作るよ。

自作のクラスを使いたいときには、「addon」のディレクトリに「.f90」形式で保存してね。そうしたら、コマンドラインからコンパイルして、ライブラリへリンクすることもできるよ。

それじゃ、また。楽しんで！
