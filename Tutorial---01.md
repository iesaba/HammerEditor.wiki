## とりあえずなにか作ろう ##

- **何作るよ**

>もちろん最初は決まって、四角形の部屋をおいてプレイヤーのスポーン位置を作ります。
>ぶっちゃけた話、小部屋を作ることです。

-----
 

- **作り方** - ここからはHammerEditorを起動できている前提でお話をします。
>まずはメニュータブの File > New でマップファイルを作ります。次にブロックツールを使ってみましょう。  

-----

>>  - ブロックツールとは？ 
ブラシというものを作るために必要不可欠なツールです。
ブラシとはHammerEditorでは簡単にいえば壁や、地面などを指します。
なくてはならないものと思ってくれれば良いです。

>``Shift`` ``+`` ``B``　でブロックツールに切り替えます。
もちろん左のツールバーにある、上から5番めのこれ![icon01](https://raw.githubusercontent.com/iesaba/HammerEditor/master/f0jZ.png)でも構いません。
切り替わったら4つあるうちの右上の画面でこんな感じに四角形を作ります。
![tutorial01](https://raw.githubusercontent.com/iesaba/HammerEditor/master/k5bj.png)
できたら ``Enter`` を押してください。右クリックをして**"CreateObject"**でも構いません。

-----
  
>このままだとこんな感じに、ワイヤーフレームで表示されます。
![tutorial02](https://raw.githubusercontent.com/iesaba/HammerEditor/f648650f1751ba40ed805eeb50eedd57672944a3/VYfx.png)

>なので、左上にある　![camera01](https://raw.githubusercontent.com/iesaba/HammerEditor/9fc76ee896406995851861d6ae07939f93844344/1xn6.png)　これをクリックして、3D Texturedに変更します。

>そうするとテクスチャがついた状態で表示されます。 ![camera02](https://raw.githubusercontent.com/iesaba/HammerEditor/8515f7b25da164f687e2d4db2f4105ae47eb17c8/wVV2.png)     
  ですが、ピンクとブラックのタイルみたいなテクスチャになってしまっているのです。このテクスチャは、存在しないテクスチャ、またはエラーを吐いているテクスチャなどの問題がある場合に出るテクスチャです。通称"**テクスチャエラー**"と呼びます。
この問題はあとで解決しても構わないのですが、忘れないように今のうちに片付けてしまいましょう。

>まずはテクスチャツールを選択してください。
>>- テクスチャツールとは？
そのままですが、テクスチャを変更できるツールです。このツールもなくてはならないツールなので、ちゃんと覚えましょう。使い方は至ってシンプルですぐ簡単に使えます。

>テクスチャツールのホットキーは
>>``Shift`` ``+`` ``A`` です。

>左のツールバーにある![icon02](https://raw.githubusercontent.com/iesaba/HammerEditor/c725d20ed3b1866e4ac482f44d7edb44877cb935/zLa7.png)
  これでも構いません。選択したら、

--------
![textool_scr](https://raw.githubusercontent.com/iesaba/HammerEditor/ade0134bb3bf317959e5db78ede7fbffc8641743/jM5g_edited.png)
>このような画面が出てくるので、 ``Browse`` を押してください。
次に、![textool_browse1](https://raw.githubusercontent.com/iesaba/HammerEditor/master/yRMy_edited.png)
>ブラウズ画面が出てくるので、``Filter``で、``measure``と入力します。そうしますと、左上に![textool_browse2](https://raw.githubusercontent.com/iesaba/HammerEditor/58b295ddae1234b75097d388a2f41e937624160f/X68j.png)
>``dev/dev_blendmeasure``  
というテクスチャが出てきますので、今回はこれを使用します。選択はダブルクリックで選択できます。

-----
![tex_tool](https://raw.githubusercontent.com/iesaba/HammerEditor/4064e5430dca834e5fbdf75b4bc0903af3d0fad9/MHZj.png)
この画面になったら、4つある画面左上のカメラを見てみます。
![camera02](https://raw.githubusercontent.com/iesaba/HammerEditor/8515f7b25da164f687e2d4db2f4105ae47eb17c8/wVV2.png)
先ほどと同じ画面です。これの上の面を右クリックしてみてください。
![camera03](https://raw.githubusercontent.com/iesaba/HammerEditor/9dd318625f4a7055e62b8b8e9ea985d24700a653/d3R8.png)
このようにテクスチャの色が変更されました。
ですが、一つ問題があります。感が良い人は既に気づいているでしょうが、**テクスチャが違います**。この現象はテクスチャの表示方法によって起こってしまっている現象です。先ほどのカメラ選択は、3D Textured を選択していましたが、それを使うとこのように正しくテクスチャが表示されないので気をつけるようにしましょう。
正しく動作してくれるのは、3D Shaded Textured Polygons というカメラモードです。先ほどのやり方で、変えて見ましょう。
![camera04](https://raw.githubusercontent.com/iesaba/HammerEditor/ebc3e6e0de62cd39b7bcb802f8793a34e0aea7a3/GA3T.png)
今度はちゃんと表示されました。

