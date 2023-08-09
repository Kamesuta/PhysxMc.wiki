# PhysxMC
Minecraftの裏側で[Nvidia PhysX](https://ja.wikipedia.org/wiki/PhysX)の物理次元をエミュレートし、Minecraftのオブジェクトに豊かな物理演算を提供します。<br>

## 導入方法
[PaperMC](https://papermc.io/downloads/paper)のサーバーを立ち上げて、Pluginsに[これ](https://github.com/Kamesuta/PhysxMc/releases/download/v1.0.0/physxmc.jar)と[ProtocolLib](https://www.spigotmc.org/resources/protocollib.1997/)を入れて下さい。<br>

## コマンドリスト
/physxmc reset: 物理演算をリセットする<br>
/physxmc debugmode: 右クリックで持っているアイテムが投げられたり掴めたりするデバッグモード(機能お試しモード)を有効/無効にする<br>
/physxmc density {float型}: 召喚する物理オブジェクトの既定の密度を設定する<br>
/physxmc updatecurrentchunk: プレイヤーが今いるチャンクの地形をリロードする<br>
/physxmc summon {縦}　{高さ}　{横}: テストオブジェクトを1個召喚する<br>
/physxmc gravity {x}　{y}　{z}: 重力の大きさを設定する<br>

## 単体での操作方法

## 開発者向け