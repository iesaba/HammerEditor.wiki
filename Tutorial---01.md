## とりあえずなにか作ろう ##



- **何作るよ**

>もちろん最初は決まって、四角形の部屋をおいてプレイヤーのスポーン位置を作ります。
ぶっちゃけた話、小部屋を作ることです。


- **作り方** - ここからはHammerEditorを起動できている前提でお話をします。
>まずはメニュータブの File > New でマップファイルを作ります。次にブロックツールを使ってみましょう。  

>>  - ブロックツールとは？ 
ブラシというものを作るために必要不可欠なツールです。
ブラシとはHammerEditorでは簡単にいえば壁や、地面などを指します。
なくてはならないものと思ってくれれば良いです。

>``Shift`` ``+`` ``B``　でブロックツールに切り替えます。 
もちろん左のツールバーにある、上から5番めのこれ![icon01](https://raw.githubusercontent.com/iesaba/HammerEditor/91693d46cd3450c7e7ca81c84ba50eb955903143/Tutorial-01/f0jZ.png)でも構いません。
切り替わったら4つあるうちの右上の画面でこんな感じに四角形を作ります。
![tutorial01](https://raw.githubusercontent.com/iesaba/HammerEditor/91693d46cd3450c7e7ca81c84ba50eb955903143/Tutorial-01/k5bj.png)
できたら ``Enter`` を押してください。右クリックをして**"CreateObject"**でも構いません。
  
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

>左のツールバーにある![icon02](https://raw.githubusercontent.com/iesaba/HammerEditor/c725d20ed3b1866e4ac482f44d7edb44877cb935/zLa7.png)これでも構いません。選択したら、  
![textool_scr](https://raw.githubusercontent.com/iesaba/HammerEditor/ade0134bb3bf317959e5db78ede7fbffc8641743/jM5g_edited.png)  
>このような画面が出てくるので、 ``Browse`` を押してください。
次に、![textool_browse1](https://raw.githubusercontent.com/iesaba/HammerEditor/master/yRMy_edited.png)
>ブラウズ画面が出てくるので、``Filter``で、``measure``と入力します。そうしますと、左上に![textool_browse2](https://raw.githubusercontent.com/iesaba/HammerEditor/58b295ddae1234b75097d388a2f41e937624160f/X68j.png)
>``dev/dev_blendmeasure``  
というテクスチャが出てきますので、今回はこれを使用します。選択はダブルクリックで選択できます。
![textool](https://raw.githubusercontent.com/iesaba/HammerEditor/4064e5430dca834e5fbdf75b4bc0903af3d0fad9/MHZj.png)
この画面になったら、4つある画面左上のカメラを見てみます。
![camera02](https://raw.githubusercontent.com/iesaba/HammerEditor/8515f7b25da164f687e2d4db2f4105ae47eb17c8/wVV2.png)  
先ほどと同じ画面です。これの上の面を右クリックしてみてください。
![camera03](https://raw.githubusercontent.com/iesaba/HammerEditor/9dd318625f4a7055e62b8b8e9ea985d24700a653/d3R8.png)    
このようにテクスチャの色が変更されました。
ですが、一つ問題があります。感が良い人は既に気づいているでしょうが、**テクスチャが違います**。この現象はテクスチャの表示方法によって起こってしまっている現象です。先ほどのカメラ選択は、3D Textured を選択していましたが、それを使うとこのように正しくテクスチャが表示されないので気をつけるようにしましょう。
正しく動作してくれるのは、3D Shaded Textured Polygons というカメラモードです。先ほどのやり方で変えてみましょう。
![camera04](https://raw.githubusercontent.com/iesaba/HammerEditor/ebc3e6e0de62cd39b7bcb802f8793a34e0aea7a3/GA3T.png)  
今度はちゃんと表示されました。
ですが、この状態では完全とは言えないので、すべての面にテクスチャを貼ることにします。
このままテクスチャツールでテクスチャを貼ってもいいのですが、少々手間がかかるので、一気にやってしまいましょう。

-----
やり方は、まず選択ツールを選択します。
>> - 選択ツールとは？
その名の通り、オブジェクトなどを選択するツールです。ブラシを変形させることもできます。
>>選択ツールのホットキーは ``Shift`` ``+`` ``S`` です。

>左のツールバーにある![slct_tool](https://raw.githubusercontent.com/iesaba/HammerEditor/c87ddb04be0a1d618c7f4a8a93162cd6f5406946/0GPZ.png)でも構いません。
次にブラシを選択します。選択すると![slcted](https://raw.githubusercontent.com/iesaba/HammerEditor/3323057ab92e58f42d630414b5b837f38efb27a7/RIvE.png)  
>このようにマスクが表示されます。この状態でテクスチャツールに切り替えます。

>切り替えたら、先ほどと同じように``Browse``で``measure``を検索します。左上に出てくる``dev_blendmeasure``を選択し、``Apply`` を押します。  
>![textool](https://raw.githubusercontent.com/iesaba/HammerEditor/db70ae5815b0c5d7085125415656635a3a73c2c3/h0En_edited.png)

-----

テクスチャを貼り付けることができました![textured](https://raw.githubusercontent.com/iesaba/HammerEditor/299aef42f8b4f7147992ae71ce6961347bdd9689/R81Z.png)

>テクスチャは無問題ですが、このままだとプレイヤーがスポーンするスペースがありません。
プレイヤーがスポーンするには最低でも**73units**必要です。
ここで初めて登場しますが、CS:GOのみならず、Valve系統のゲームでの寸法は**Units**です。
Unitsという概念が存在する以上、すべてUnits計算で作らないといけません。
ですが、別にとても細かい作りにしない場合はそんなにこだわらなくても対して変わりません。  
  
1  =   0.75"   =   19.05mm  
2  =   1.5"    =   38.10mm  
4  =   3"      =   76.20mm  
8  =   6"      =  152.40mm  
16  =   1'      =  304.80mm  
32  =   2'      =  609.60mm  
64  =   4'      =    1.22m  
128  =   8'      =    2.44m  
160  =  10'      =    3.05m  
256  =  16'      =    4.88m  
512  =  32'      =    9.75m  

Valve公式サイトより引用 - [引用元](https://developer.valvesoftware.com/wiki/Dimensions)  

  

>といった具合に、変換するとこんなかんじですが、いちいち気にしていたら作業も進みが悪くなるので、深く考えずにやりましょう。
で、なぜこの話をしたかというと、プレイヤーやモデルなどにもUnitsという概念が存在するのです。

-----

- どういうことだってばよ。
>簡単な話、プレイヤーより大きいサイズのスポーン場所を作らないとプレイヤースポーンはうまく動作してくれないのです。
プレイヤーサイズは  
  
>>高さ - 72  
しゃがみ - 54  
横幅 - 32  
※すべてUnits
  
>という感じです。つまり、スポーンさせたい場所は 72, 32, Unitsよりも大きく作らなければなりません。
>極端な話、73, 33, で作っても良いのですが、上手く動作するかはわかりません。
ということで、一番最初に作ったブラシのサイズは幅が512unitsあるのです。
が、しかし縦幅は64unitsしか存在しないので、このままだとプレイヤーが壁の中にスポーンすることになります。

-----
- *かべのなかにいる*  

>というわけで、ブラシのサイズを変えます。
先ほどの選択ツールに切り替えます。
次に右下、もしくは左下の画面でこの通りのサイズまで形を変えます。
選択範囲のふちを選択して、ドラッグすると形を変えられます。
![size](https://raw.githubusercontent.com/iesaba/HammerEditor/299aef42f8b4f7147992ae71ce6961347bdd9689/CpP2.png)
  
>大きさは変えられましたが、このままだとまだプレイヤーが正しくスポーンできないので、今度は中に空洞を作ることにします。
選択ツールのまま、4つの画面のうち、グリッドが表示されている画面で、ブラシを選択します。
グリッドとは、ぶっちゃけちゃうと線です。縦と横に均等に線が表示されています。これを**グリッド**と呼びます。上の画像で言えば右上と左下、右下の画面がグリッドが表示されています。
  
>選択したら、右クリックを押します。そうするとサブメニューが出るので、``Make Hollow``を選択してください。
![submenu](https://raw.githubusercontent.com/iesaba/HammerEditor/bc218cb31c2bda2efa29c68890d2b8c88d87876a/suZ0_edited.png)

>すると、こんなのが出てくるので、  
![hollow](https://raw.githubusercontent.com/iesaba/HammerEditor/63b295dbc157b7b7e6d1ea06fb6269e2d880e26f/Tutorial-01/HoWD.png)  
別にこの数値のままでも問題ないので、このままOKを押します。
>このように囲めていれば大丈夫です。
>![hollow2](https://raw.githubusercontent.com/iesaba/HammerEditor/91693d46cd3450c7e7ca81c84ba50eb955903143/Tutorial-01/XclI.png)
>箱の中がちゃんと空洞になっているか確かめてみましょう。
>3D上で視点を動かすにはカメラツールを使います。
>>- カメラツールとは？
3Dのモデルなどをいろいろな方向などから見ることができるツールです。
これも覚えないと後々苦労します。ホットキーは``Shift`` ``+`` ``C``です。
>操作方法は`W, A, S, D`、左クリックを押しっぱなしで方向を変えられます。
>右クリックを押しっぱなしで視点を固定しながら左右上下へ移動できます。
>
>![cameraicon](https://raw.githubusercontent.com/iesaba/HammerEditor/91693d46cd3450c7e7ca81c84ba50eb955903143/Tutorial-01/ryyb.png)これでも構いません。

>とりあえず`W`を押して中を見てみました。![hollow3](https://raw.githubusercontent.com/iesaba/HammerEditor/7fd7a9fab56fbd41e32e36d22ef5c56c57c2f925/Tutorial-01/lU7F.png)  
>中はちゃんと空洞になっていることが確認できました。
では次に、プレイヤーがスポーンするために必要なエンティティを設置したいと思います。

>> - エンティティとは？
>"Entity"とはいろいろな機能を総合してエンティティと呼びます。
例えばプレイヤーのスポーンポイントもエンティティですし、マップ上のモデルや空き缶、ドラム缶などもエンティティです。光源やパーティクルなどもエンティティの一つです。マップを作る際には必ず必要で、ブラシと並ぶぐらい重要です。

>まずはエンティティツールを選択します。
>>- エンティティツールとは？
エンティティは上記の通り。エンティティツールはそのエンティティを設置するためのツールです。ホットキーは、``Shift`` ``+`` ``E``です。

>これ![entityicon](https://raw.githubusercontent.com/iesaba/HammerEditor/dfd581620c974c2e38be095bcbafc370abd70011/Tutorial-01/Ylua.png)でも構いません。
>切り替えたら、まずは右のツールバーを見てください。  
![toolbar](https://raw.githubusercontent.com/iesaba/HammerEditor/0b75ce47bcb2e61c45645c025aad2d2ecd1aae09/Tutorial-01/7qMb_edited.png)  
`Objects`が`info_player_terrorist`であればOKです。
では、適当な場所を左クリックして設置してみましょう。  
![entity01](https://raw.githubusercontent.com/iesaba/HammerEditor/3a6887989fe88d5b61cb370a13d4921cea02f03e/Tutorial-01/VxPa.png)  
こうなりました。  
![set](https://raw.githubusercontent.com/iesaba/HammerEditor/master/Tutorial-01/ZTA8.png)  
このままだと、腰から下が埋まってしまっているので上手くスポーンはしてくれません。なので、選択ツールを使って少し上に移動させます。 
 
>こんなかんじ  
![set1](https://raw.githubusercontent.com/iesaba/HammerEditor/master/Tutorial-01/b34o.png)  
見て分かる通り、スポーンするプレイヤーはTRです。
CTをスポーンさせることも可能ですが、今は特に必要ないのでこのまま続けます。  

>上手く設置できた！だけどまだ足りないものがあります。そう**光**がありません。マップを作るにあたって光はとても重要な要素です。これがないとおかしなライティングになってしまったり、マップを作成することができなかったりするので、ちゃんとライトは設置するようにしましょう。

>ライトは`light`というエンティティ名です。他にもいろいろな光源がありまして、太陽の光を再現する`env_sun`、環境光を作る`light_environment`、指定した角度に光を作り出す`light_spot`といったエンティティがあります。
>今回は、通常の光源の`light`を使用します。

>設置する場所は、ここにします。   
>![light01](https://raw.githubusercontent.com/iesaba/HammerEditor/5f3e2ec4569abaf30e2061c13505aabe8e60ddf5/Tutorial-01/NLBL.png)  
>変な場所にできてしまった場合は、選択ツールで移動させます。今回はここにしました。  
>![light02](https://raw.githubusercontent.com/iesaba/HammerEditor/5f3e2ec4569abaf30e2061c13505aabe8e60ddf5/Tutorial-01/LfKm.png)  
>光源もおいたし、プレイヤースポーンもおいた、スポーン場所はちゃんとなってる！。ということで、マップをビルドしてみましょう。

>マップをビルド(コンパイル)するには、まず  
>File > Run Map    を選択してください。  

>>ビルドのホットキーは `F9`　です。  

>そうしますと、マップの保存先が出てきますので、
>![save_01](https://raw.githubusercontent.com/iesaba/HammerEditor/a066ce1bfe69749bd631e2e68d6fe9fb38031a7e/Tutorial-01/42Rc.png)  
>適当な場所に保存しましょう。  
>保存する際には、マップ名が必要なのでマップ名を入力します。その後、保存を押しましょう。
>![save_02](https://raw.githubusercontent.com/iesaba/HammerEditor/a066ce1bfe69749bd631e2e68d6fe9fb38031a7e/Tutorial-01/ECse_edited.png)  
>保存を押すと、ビルド設定の画面が出ます。  
>![build](https://raw.githubusercontent.com/iesaba/HammerEditor/a066ce1bfe69749bd631e2e68d6fe9fb38031a7e/Tutorial-01/S0Wg_edited.png)  
>ですが今回は、特に設定することもないのでこのままOKを押してください。
>そうすると、コマンドプロンプトのようなものが立ち上がりますが、すぐに消えてしまいます。これはマップのビルド状況を表したパラメータなどが書かれているものです。マップに何かしらバグなどがある場合、ここに赤い文字で何かしら書かれます。そしてログとして書き出されます。ですが今回は特にエラーもなくビルドできると思うのですぐに消えると思います。

>しばらくすると、CS:GOが立ち上がります。
陣営はTRしか置いていないのでTRを選択します。

>すると、ちゃんとスポーンしてくれました。
![spawned](https://raw.githubusercontent.com/iesaba/HammerEditor/a066ce1bfe69749bd631e2e68d6fe9fb38031a7e/Tutorial-01/sNRu.png)    

>購入もBOTもありませんが、とりあえずは完成です。
>次は、対人戦(BOT戦)も可能にしてみましょう。
