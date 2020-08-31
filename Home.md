UniFlare は、リアルタイムで美麗なフレアを描画することを目的とした、 Unity のためのオープンソースフレアライブラリです。

コンセプトや操作感においては、 [VideoCopilot社](https://www.videocopilot.net/) の [OpticalFlares](https://www.videocopilot.net/products/opticalflares/) というフレア製品に強い影響を受けています。そのため、 Optical Flares をすでに使用したことのある人は馴染みのある操作感でフレアを作成することができるでしょう。

※フレアシステムの概要を理解するために、 [Optical Flaresのチュートリアル](https://flashbackj.com/product/optical-flares-plug-in#fbj-nav-%e3%83%81%e3%83%a5%e3%83%bc%e3%83%88%e3%83%aa%e3%82%a2%e3%83%ab) が参考になるかもしれません。

また、 UniFlare の特徴として、リアルタイムでの描画のために、パフォーマンスを気にかけているということがあります。詳細は別のページに記載する予定ですが、UGUIにおいては、フレアのコンポーネントが増えても、Canvasバッチングが効果的に働くように工夫して実装されています。