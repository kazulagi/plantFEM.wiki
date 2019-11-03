2019/11/3追記

Dear readers,

We receive some requests about the GUI of SiCroF from researchers in the field of crop science and civil engineering. Although we know the importance of a nice GUI, it is difficult to have time and effort to create GUI. Now we would like to create API for Blender to use the Blender platform as a GUI of the SiCroF and some incomplete modules are put in ./src/BlenderClass. If you have some ideas or codes, please help us.

Then, we use the Jupyter-notebook and the Gmsh as GUIs until, at least, next January.

Cheers,
Haruka Tomobe

Japanese:
SiCroFについて、GUI操作が可能なようにしてほしいというリクエストをたくさん頂いたので、BlenderのGUIを間借りして実装しようとしたら、とても面倒くさいことが発覚した。外部ファイルを読み込むメソッドを実装することすら容易でない。すっかり疲弊したのでしばらく放置します。

SiCroFのGUIは当面のところ、これまで通りjupyter-notebookとGmshでやろうと思います。また、Windows対応についてはコストが大きいため、しばらくできなさそうです。向こう3ヶ月くらいはmacOSとLinux上でのみ動く感じになります。Windows版のデバッガー募集中です。
