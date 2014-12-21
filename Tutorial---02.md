## 対人戦を可能にしてみる ##
- 前提条件
> - 前回と同じものが用意出来ていること。
> - 基本的なことを覚えていること。
> 
> このくらいっす。

- 何やんのよ
>バイゾーン(Buyzone)とプレイヤー数を増やします。
>ついでに、前回説明しなかった細かなところも説明します。

- 作り方
>とりあえず、前回完成させたものと同じものを用意しました。
>これにちょい足ししていきましょう。  
![view](https://raw.githubusercontent.com/iesaba/HammerEditor/master/Totorial-02/2014y12m17d_180632390_edited.png)    
>この画像で見て欲しいところは、4つの画面すべてです。
>左上はデフォルトだと3Dビューとなっており、**カメラツール***を使うか、十字キー `←↑↓→`　で視点を動かし、マウスホイールで移動することが可能です。いちいちカメラツールを使うのが面倒くさいとき使うと良いでしょう。
右上は "Top"　つまり真上から見た状態。左下は"Front"、正面から見た状態です。右下は"Side"横から見た状態です。  
こうするとわかりやすいでしょうか。  
![view_](https://raw.githubusercontent.com/iesaba/HammerEditor/master/Totorial-02/2014y12m18d_164846367.jpg)  
わかったということで話を進めます。  
まずは、プレイヤーエンティティを選択します。その後、`Ctrl` `+` `C`でコピーします。右クリックを押してCopyを選んでも構いません。そして`Ctrl` `+` `V`で貼り付けましょう。そうすると２つに増えるはずです。  
![player_entity](https://raw.githubusercontent.com/iesaba/HammerEditor/master/Totorial-02/2014y12m18d_164925653.jpg)  
このままだと、TRだけで戦うことになるので、CTも増やしてみます。
`Ctrl`キーを押しながら２つを選択してください。そして、画像のようにコピー&ペーストしましょう。  
![player_entity_2](https://raw.githubusercontent.com/iesaba/HammerEditor/master/Totorial-02/2014y12m18d_164957638.jpg)  
置けたら、今度は２つ選択したまま右クリックを押して、Transformを選択します。`Ctrl` `+` `M`でも構いません。  
![transform](https://raw.githubusercontent.com/iesaba/HammerEditor/master/Totorial-02/2014y12m18d_165105036_edited.png)  
そうするとこのような画面が出てくるので、  
![transform_1](https://raw.githubusercontent.com/iesaba/HammerEditor/master/Totorial-02/2014y12m18d_165159902.jpg)  
`Z`軸に180と入力します。  
![transform_2](https://raw.githubusercontent.com/iesaba/HammerEditor/master/Totorial-02/2014y12m18d_165205918.jpg)  
トランスフォームは3種類あり、Rotateは方向を変えます。Scaleは大きさ、Moveは移動です。
どれも`X` `Y` `Z`の軸を指定して行います。軸を理解していないと、後々苦労すると思うので、覚えておいてください。今回は`Z`軸を支点としていますので、Topビューから見た時の角度ということです。OKを押すとこのような向きになると思います。  
![transform_3](https://raw.githubusercontent.com/iesaba/HammerEditor/master/Totorial-02/2014y12m18d_165223552.jpg)  
次に、CTに変えたいので右クリックを押してPropertiesを選択します。  
![Properties](https://raw.githubusercontent.com/iesaba/HammerEditor/master/Totorial-02/2014y12m18d_165302402.jpg)  
するとこのような、なんだか小難しい画面が出てきます。    
![Properties_2](https://raw.githubusercontent.com/iesaba/HammerEditor/master/Totorial-02/2014y12m18d_165317577.jpg)  
この画面はプロパティと呼ばれるもので、特定のエンティティなどを細かく設定することができます。一括で変更することも可能なので、覚えておいて損はありません。`Ctrl` `+` `左クリック` でエンティティやブラシを同時に選択できます。   
では次に、左上のClassを選択します。  
![properties_3](https://raw.githubusercontent.com/iesaba/HammerEditor/master/Totorial-02/2014y12m18d_165329235.jpg)  
今回はCTを選択しますので、`info_player_counterterrorist`を選択してください。
こうなったら、右下の適用を押してください。  
![properties_4](https://raw.githubusercontent.com/iesaba/HammerEditor/master/Totorial-02/2014y12m18d_165334175.jpg)  
こんな感じになったでしょうか。  
![ct_comp](https://raw.githubusercontent.com/iesaba/HammerEditor/master/Totorial-02/2014y12m18d_165344538.jpg)  
これで、対人戦が可能になりました。次はBuyzoneを設置してみます。  
ブラシを作るのですが、その前にテクスチャを別のものに変更します。  
![texture](https://raw.githubusercontent.com/iesaba/HammerEditor/master/Totorial-02/2014y12m18d_165404348.jpg)  
テクスチャの変え方は前回説明しましたので、今回は省略させていただきます。
今回使用するテクスチャは、`tool/tools_trigger`を使用します。  
CS:GOにかかわらず、SourceEngine系のゲームもっといえばGoldSrc系のゲームではテクスチャによって属性が変わるということを覚えておいてください。これはいつか説明します。多分。  
では、このようにブラシを作りましょう。  
![brush_tex](https://raw.githubusercontent.com/iesaba/HammerEditor/master/Totorial-02/2014y12m18d_165443362.jpg)  
こんなかんじ。
![brush_tex2](https://raw.githubusercontent.com/iesaba/HammerEditor/master/Totorial-02/2014y12m18d_165453559.jpg)  
このままだと、ブラシと同じ扱いですので、エンティティに変換します。  
![brush_entity](https://raw.githubusercontent.com/iesaba/HammerEditor/master/Totorial-02/2014y12m18d_165458727.jpg)  
Tie to entityを選択してください。`Ctrl` `+` `T`でも構いません。
すると、プロパティが出てくるので、エンティティは`func_buyzone`を選択します。
![buyzone](https://raw.githubusercontent.com/iesaba/HammerEditor/master/Totorial-02/2014y12m18d_165527360.jpg)  
購入可能なチームも設定可能ですが、今回はデフォルトである、All teamsを選択します。
これで、完成です。  
まああとは適当に箱を置くなりして・・・・  
![comp1](https://raw.githubusercontent.com/iesaba/HammerEditor/master/Totorial-02/2014y12m18d_165623656.jpg)  
ビルドします。  
![build](https://raw.githubusercontent.com/iesaba/HammerEditor/master/Totorial-02/2014y12m18d_165658317.jpg)  
今回はこれでおしまいです。次はいきなりですがDeathrunを作ってみましょう。  












