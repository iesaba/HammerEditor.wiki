## とりあえずなにか作ろう ##

- **何作るよ**

>もちろん最初は決まって、四角形の部屋をおいてプレイヤーのスポーン位置を作ります。
>ぶっちゃけた話、小部屋を作ることです。

 

- **作り方** - ここからはHammerEditorを起動できている前提でお話をします。
>まずはメニュータブの File > New でマップファイルを作ります。次にブロックツールを使ってみましょう。
>> - ブロックツールとは？
ブラシというものを作るために必要不可欠なツールです。
ブラシとはHammerEditorでは簡単にいえば壁や、地面などを指します。
なくてはならないものと思ってくれれば良いです。

-
>``Shift`` ``+`` ``B``　でブロックツールに切り替えます。
もちろん左のツールバーにある、上から5番めのこれ![icon01](https://raw.githubusercontent.com/iesaba/HammerEditor/master/f0jZ.png)でも構いません。
切り替わったら4つあるうちの右上の画面でこんな感じに四角形を作ります。
![tutorial01](https://raw.githubusercontent.com/iesaba/HammerEditor/master/k5bj.png)
できたら ``Enter`` を押してください。右クリックをして"CreateObject"でも構いません。
  
>このままだとこんな感じに、ワイヤーフレームで表示されます。
![tutorial02](https://raw.githubusercontent.com/iesaba/HammerEditor/f648650f1751ba40ed805eeb50eedd57672944a3/VYfx.png)

>なので、左上にある　![camera01](https://raw.githubusercontent.com/iesaba/HammerEditor/9fc76ee896406995851861d6ae07939f93844344/1xn6.png)　これをクリックして、3D Texturedに変更します。

>そうするとテクスチャがついた状態で表示されます。 ![camera02](https://raw.githubusercontent.com/iesaba/HammerEditor/8515f7b25da164f687e2d4db2f4105ae47eb17c8/wVV2.png) ですが、ピンクとブラックのタイルみたいなテクスチャになってしまっているのです。このテクスチャは、存在しないテクスチャ、またはエラーを吐いているテクスチャなどの問題がある場合に出るテクスチャです。通称"**テクスチャエラー**"と呼びます。
この問題はあとで解決しても構わないのですが、忘れないように今のうちに片付けてしまいましょう。

>まずはテクスチャツールを選択してください。
>>- テクスチャツールとは？
そのままですが、テクスチャを変更できるツールです。このツールもなくてはならないツールなので、ちゃんと覚えましょう。使い方は至ってシンプルですぐ簡単に使えます。
