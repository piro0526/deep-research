# 経路探索アルゴリズムの包括的技術変遷：古典理論から認知的ナビゲーションへの進化

## 概要

本報告書は、計算機科学、ロボティクス、人工知能の交差点に位置する「経路探索問題（Pathfinding Problem）」の研究史と技術的変遷を、数学的基礎から最先端の認知モデルに至るまで網羅的に調査・分析したものである。経路探索とは、ある起点から終点までの最適経路を求める問題であり、その研究はグラフ理論に端を発する。単なるグラフ上の二点間最短接続問題として始まったこの領域は、計算資源の増大、ネットワークの巨大化、および実環境の動的・不確実な性質への対応を迫られる中で、極めて高度な分化と進化を遂げてきた。

本稿ではまず、ダイクストラ法やA\*といった古典的アルゴリズムの理論的完全性（Completeness）と最適性（Optimality）の証明から議論を開始する。続いて、ロボット工学の要請から生まれた動的環境対応技術（D\*、人工ポテンシャル場法）や、高次元連続空間におけるサンプリングベース手法（RRT\*、Hybrid A\*）の数学的保証と実装上の課題を詳述する。さらに、Google Mapsに代表される大陸規模の道路ネットワークにおけるクエリ応答をミリ秒単位で実現した階層的探索技術（Contraction Hierarchies、Hub Labeling）のアルゴリズム的革新や、ゲーム開発における特殊最適化（ジャンプポイント検索）についても深く掘り下げる。

加えて、近年の物流倉庫自動化（Amazon Robotics等）に伴うマルチエージェント経路探索（MAPF）の爆発的な計算複雑性への挑戦（CBS、PBS）、深層学習と記号的推論の融合によるニューラル経路探索（Neural A\*、GNN）の台頭を分析する。最終章では、大規模言語モデル（LLM）を用いた意味論的ナビゲーションと量子コンピューティングがもたらす潜在的なパラダイムシフトについて展望し、経路探索技術が「計算」から「認知」へと進化する過程を体系化する。

---

## 第1章 探索の理論的礎石：決定論的アルゴリズムの確立（1950–1960年代）

経路探索問題の原点は、グラフ理論における最短経路問題（Shortest Path Problem）に帰着する。1950年代から1960年代にかけて確立された古典的アルゴリズムは、現代のあらゆる高度なナビゲーションシステムの基礎レイヤーとして機能しており、その理解は必須である。オペレーションズリサーチ（OR）やグラフ理論の問題としてスタートしたこの分野では、まず単一始点の最短経路に対する基本的解法が確立され、次いでヒューリスティック探索の概念がAI研究から導入されることで、計算効率の飛躍的な改善が実現された [^1][^2]。

### 1.1 ダイクストラ法：貪欲的探索の数学的保証

1959年、エドガー・ダイクストラ（Edsger W. Dijkstra）によって提唱されたダイクストラ法は、非負の重みを持つグラフ $G = (V, E)$ における単一始点最短経路問題を解くための最初の効率的なアルゴリズムである [^1][^2]。ダイクストラ自身は1956年に着想を得ており、3年後の1959年に正式に発表した [^3]。

本手法の本質は、未確定ノード集合の中から、始点からの距離 $d[v]$ が最小であるノード $u$ を貪欲に選択し、その近傍ノード $v$ への経路を「緩和（Relaxation）」するプロセスにある。緩和操作は以下の不等式更新として定義される：

$$d[v] = \min(d[v], d[u] + w(u, v))$$

ここで $w(u, v)$ はエッジの重みである。ダイクストラ法の計算効率は、未確定ノードの管理に使用するデータ構造に大きく依存する。単純な配列を用いた場合は $O(|V|^2)$ となるが、バイナリヒープを用いることで $O((|E| + |V|) \log |V|)$、フィボナッチヒープを用いれば $O(|E| + |V| \log |V|)$ まで高速化される [^1]。

しかし、ダイクストラ法は「無情報の探索（Uninformed Search）」であるため、ゴールの方角に関係なく、等コストの波紋が同心円状に広がるように探索空間が拡大する [^5]。これは探索範囲が全ノード数に対して線形に増加することを意味し、数百万ノードを持つ大規模グラフにおいては計算資源の浪費となる致命的な欠点であった。それでもなお、ダイクストラ法は計算機による最短経路計算の礎を築き、ネットワーク通信路制御や交通経路探索などの原型として広く用いられた [^2]。

### 1.2 ベルマン–フォード法とフロイド–ワーシャル法

ダイクストラ法が非負エッジ重みを前提とするのに対し、1958年に提案された**ベルマン–フォード法**は負の重みを含むグラフにも対応した [^2]。各辺を逐次緩和する手法で、$O(|V| \cdot |E|)$ の計算量を持ち、負閉路の検出も可能である。ダイクストラ法が適用できない負コスト弧を含むネットワーク（例えば通信コストの割引が存在するネットワーク）における経路計画に有用であった。

さらに1962年には、全頂点間の最短距離を動的計画法で一括計算する**フロイド–ワーシャル法**が登場した [^2]。$O(|V|^3)$ の計算量ながら、小規模グラフでの全対間経路解析や距離行列計算において実用的であった。これら初期のアルゴリズム群は、経路探索の問題設定を単一経路から全対間、さらに複数経路へと拡張し、グラフ上の経路問題に対する定式化と解法の基本を確立した [^2]。

### 1.3 A\*アルゴリズム：ヒューリスティックによる指向性の獲得

1968年、Hart、Nilsson、RaphaelによってA\*（A-Star）アルゴリズムが発表された [^4][^5]。A\*はダイクストラ法の無駄な探索を抑制するために「ヒューリスティック関数 $h(n)$」を導入し、経路探索に質的な変革をもたらした。A\*は以下の評価関数 $f(n)$ を最小化する順序でノードを展開する：

$$f(n) = g(n) + h(n)$$

ここで、$g(n)$ は始点からノード $n$ までの実コスト、$h(n)$ はノード $n$ からゴールまでの推定コストである [^5][^7]。これは従来全ノードを視野に入れていたダイクストラ法に比べ「ゴール方向に有望な経路」を重点的に調べる戦略であり、グリッドマップなどでは大幅な高速化が実現される。

#### 1.3.1 許容性と一貫性

A\*が最適解（最短経路）を保証するためには、ヒューリスティック関数 $h(n)$ が「許容的（Admissible）」である必要がある。すなわち、真の最短残存コストを $h^*(n)$ としたとき、常に $h(n) \le h^*(n)$ でなければならない [^5][^6]。例えば、道路ネットワーク上の移動において、ユークリッド距離（直線距離）は決して実際の道路距離を上回らないため、許容的なヒューリスティックとなる。

さらに、一度訪れたノードを再展開しない効率的な探索を行うためには、「一貫性（Consistent）」または「単調性（Monotone）」が求められる。これは、任意の隣接ノード $n, n'$ に対して

$$h(n) \le c(n, n') + h(n')$$

が成立することであり、三角不等式に相当する。一貫性がある場合、A\*は各ノードをその最適な $g$ 値で初めて展開することが保証される [^4]。

#### 1.3.2 A\*のバリエーション

A\*はビデオゲームや初期のカーナビゲーションにおいて事実上の標準となったが、メモリ制約の厳しい環境向けにいくつかの派生アルゴリズムが開発された。**IDA\***（Iterative Deepening A\*, 1985年）は反復深化とA\*を組み合わせ、メモリ使用量を $O(bd)$ に抑えつつ最適性を保証する手法である [^9]。また、メモリ容量に応じて挙動を変える**SMA\***（Simplified Memory-Bounded A\*）も提案された [^9]。しかし、A\*であっても、大陸規模のグラフや高次元空間においては展開すべきノード数が依然として膨大であり、リアルタイム応答には不十分であった。これが後述する「前処理技術」への移行を促す要因となった。

### 1.4 その他の探索戦略：双方向探索と反復深化

1960–70年代には、グラフ探索全般の効率改善に資するテクニックも多数考案された。**双方向探索**は始点と終点から同時に探索を進め、両者が出会った時点で経路を構成する手法であり、探索空間を概ね半減させることができる。また、1974年に提案された**反復深化（Iterative Deepening）**は深さ制限探索を段階的に拡大することで、深さ優先探索のメモリ効率と幅優先探索の最適性を兼ね備えた探索戦略を実現した。これらの基本的テクニックは後の多くのアルゴリズムの構成要素として継承されている。

---

## 第2章 動的環境への適応とリアルタイム探索（1980–1990年代）

1980年代に入ると、ロボット工学や制御分野で動的環境やリアルタイム性に対応した経路計画手法が強く求められるようになった。静的なグラフを前提とする従来手法では、未知の障害物の出現や通行止めの発生に対応できないため、環境変化に適応する新たなパラダイムが生まれた。

### 2.1 人工ポテンシャル場法（APF）

1985年に提案された**人工ポテンシャル場法**（Artificial Potential Field）は、ゴールを引力、障害物を斥力とみなした仮想的な力場を定義し、ロボットが力の勾配に沿って移動することで障害物回避を実現する手法である [^3]。APFは計算が高速で実装も容易なことから、移動ロボットの局所経路回避に広く採用された。しかし、複数の斥力が均衡することで生じる**局所最適（行き止まり）問題**が大きな課題として認識され、ファジィ制御や勾配関数改良、ランダム摂動の導入など様々な改良版が提案されている [^3][^23]。近年では人工ポテンシャル場法とRRT\*を組み合わせ、局所最適を回避しつつ効率的な経路生成を行うハイブリッド手法も報告されている [^23]。

### 2.2 D\*アルゴリズム：動的環境での増分的再計画

静的環境ではA\*で一度最適経路を求めれば十分だが、環境が動的に変化する場合、変化のたびにA\*を最初から再実行するのは計算コストの無駄である。この問題に対し、前回の探索結果を再利用する「インクリメンタル探索（Incremental Search）」というアプローチが発展した。

その代表が**D\***（Dynamic A\*、1994年）であり、スタンツ（Stentz）によって提案された [^6][^16]。D\*の特徴はゴールからスタートに向かって探索を行う点にある。ロボットが前進中に障害物を検知してエッジコストが変化した場合、D\*はその影響を受けるノードのみを特定し、コストの変化を波及（Propagate）させる。これにより、影響を受けない大部分の経路情報を保持したまま、局所的な修正のみで最適経路を再構築できる [^16][^18]。D\*は不確実な環境下でのモバイルロボット経路計画に有効であり、後述のように火星探査ローバーの経路計画にも採用された [^3]。

### 2.3 D\* LiteとLPA\*：理論的簡素化と実装の最適化

D\*は極めて強力であったが、アルゴリズムが複雑であり、正確な実装や解析が困難であった。そこでKoenigとLikhachevは2002年、より単純な理論的枠組みである**LPA\***（Lifelong Planning A\*）をベースに、D\*と等価な挙動を実現する**D\* Lite**を提案した [^16][^17]。

#### 2.3.1 rhs値と整合性

D\* Liteは、各ノード $s$ に対して2つの値を維持する：

1. $g(s)$：スタート（またはゴール）からの現在の既知の最短距離
2. $rhs(s)$（Right-Hand Side value）：親ノードの情報に基づいた、ワンステップ先読みの最短距離推定値

$$rhs(s) = \min_{s' \in Pred(s)} (g(s') + c(s', s))$$

ノードは、$g(s) = rhs(s)$ のとき「整合（Consistent）」、$g(s) \neq rhs(s)$ のとき「不整合（Inconsistent）」と定義される。不整合なノードのみが優先度付きキューに入れられ、更新対象となる。環境変化（エッジコスト $c(u, v)$ の変化）が発生すると、関連するノードの $rhs$ 値が更新され、不整合状態となる。アルゴリズムはこの不整合を解消するように波及処理を行い、最小限の計算で新しい最適解に収束する [^16][^20]。D\* Liteはグリッド上の動的経路探索に広く用いられ、実装のシンプルさからロボットの自律航行において標準的な手法の一つとなった。

### 2.4 動的ウィンドウ法（DWA）

ロボットの**局所経路計画**において、1997年に提案された**動的ウィンドウ法**（DWA: Dynamic Window Approach）は重要な手法である。DWAはロボットの速度空間で許容される速度範囲（ウィンドウ）内から衝突のない速度を選択し、障害物回避と運動学的制約を両立する。DWAはロボットの運動方程式を考慮した実時間制御が可能で、自律移動ロボットの障害物回避に広く用いられた。近年ではDWAと強化学習を組み合わせ、ロボットが学習によってDWAのパラメータを動的に調整する試みも報告されている [^49]。

### 2.5 Anytimeアルゴリズム：時間制約下の準最適解

実環境では、再計画にかけられる時間が限られている場合がある。これに対応するため、**Anytime Repairing A\***（ARA\*）や**Anytime D\***といったアルゴリズムが開発された [^16]。これらは最初はヒューリスティックの重み $\epsilon$ を大きくして（Inflation）、最適性は保証しないが素早く解（Sub-optimal solution）を見つける。その後、余った時間を使って $\epsilon$ を徐々に1に近づけながら解を改善していく。これにより、ロボットは「思考停止」することなく、即応性と最適性のバランスを動的に調整できる [^19][^20]。

---

## 第3章 連続空間と高次元動作計画：サンプリングベース手法の台頭（1990–2000年代）

自動車やロボットアームなどの物理システムは、グラフ上の離散的な点ではなく、位置・回転・関節角などを含む連続的な「コンフィギュレーション空間（C-Space）」で動作する。また、自動車は真横に移動できない（非ホロノミック拘束）などの運動学的制約（Kinodynamic Constraints）を持つため、グリッドベースの手法では空間を離散化した際に計算量が指数関数的に爆発する（次元の呪い）。1990年代後半、この問題を克服するためにランダムサンプリングを用いた経路計画手法が台頭した。

### 3.1 確率的ロードマップ（PRM）

**確率的ロードマップ法**（PRM: Probabilistic Roadmap, 1996年）は、自由空間内のランダム点をノードとしてグラフを構築し、障害物に衝突しない点同士を接続してロードマップを作成する手法である [^21]。PRMはオフラインで経路網を作成することで高速なクエリ応答を可能にし、多クエリ（Multi-query）問題に適している。ロボットマニピュレータの動作計画などに広く応用されたが、狭い通路（Narrow Passage）の発見確率が低いという課題があった [^21]。

### 3.2 RRT：高次元空間の迅速な探索

**Rapidly-Exploring Random Tree**（RRT, 1998年）はLaValleらによって提案された、高次元空間を迅速に探索する画期的な手法である [^6][^22]。RRTは探索空間に木を徐々に拡大しながらゴールを目指すアルゴリズムで、ランダムにサンプルした点に向かって既存の木から枝を伸ばすことで、空間全域を効率よくカバーする。

RRTの最大の利点は、非ホロノミック拘束を考慮した制御入力に基づいて枝を伸ばせるため、車両運動モデルを直接扱える点にある [^22]。格子に依存しないため、ロボットの関節空間など連続空間で有効であり、高次元でも計算量の爆発を抑えて実行可能な経路を高速に発見できる。ただし、ランダム性に起因して経路がジグザグになりやすく、最適性は保証されないという欠点があった。

### 3.3 RRT\*：漸近的最適性の達成

2011年、KaramanとFrazzoliは従来のRRTの最適性の欠如を解決する**RRT\***を発表した [^6][^22]。RRT\*は新しいノードを追加する際に以下の2つの追加ステップを行う：

1. **近傍探索**：新しいノードの近傍にある既存ノードの中から、最小コストで接続できる親ノードを選択する
2. **再配線（Rewiring）**：新しいノードを経由することで近傍の既存ノードへのコストが改善される場合、既存の枝を切り離し、新しいノードを親とするように配線を繋ぎ変える

この再配線プロセスにより、サンプル数 $N \to \infty$ の極限において、生成される経路が最適解に確率1で収束する「漸近的最適性（Asymptotic Optimality）」が証明された [^22]。RRT\*は現在、自動運転やドローンの経路計画におけるゴールドスタンダードの一つとなっている。以降、インフォームドRRT\*（探索範囲をヒューリスティックで限定）やBIT\*（バッチ処理で効率化）など、多数の派生アルゴリズムが提案され、ロボットの高次元プランニングにおいて事実上の標準手法群を形成している [^6]。

### 3.4 Hybrid A\*とState Lattices

構造化された道路環境（駐車場など）では、純粋なランダムサンプリングよりも効率的な手法として、運動学的制約を組み込んだグラフ探索が用いられる。

**Hybrid A\***は連続座標 $(x, y, \theta)$ を保持しつつ、グリッドマップのヒューリスティックを用いてA\*探索を行う手法である。Reeds-Shepp曲線やDubinsパスを用いて、車両が走行可能な曲線を生成する [^22]。

**State Lattices**は車両の運動モデルに基づき、ある状態から一定時間後に到達可能な状態群を事前に計算し、それらを接続して格子状のグラフ（Lattice）を構築する [^25]。これにより、運動学的制約を満たすことが保証されたグラフ探索が可能となる。State Latticesは自動運転車の経路計画において広く活用されている。

### 3.5 軌道最適化手法：CHOMPとSTOMP

サンプリングベース手法で得られた経路はしばしば蛇行しており、そのままではロボットの実行に適さない。そこで、経路計画を「障害物回避項と滑らかさ項を含むコスト関数の最小化問題」として定式化する最適化ベースのアプローチが発展した。

**CHOMP**（Covariant Hamiltonian Optimization for Motion Planning）は、初期軌道（RRT等で生成したラフな解）に対し、関数勾配法を用いて軌道全体を変形させることで、障害物を回避しつつ滑らかな軌道を生成する [^26]。**STOMP**（Stochastic Trajectory Optimization for Motion Planning）は確率的な摂動を利用して勾配情報なしに軌道を最適化する手法であり、微分不可能なコスト関数にも対応できる。**TrajOpt**は逐次凸計画法を用いた高速な軌道最適化を実現する。これらの最適化手法はRRT\*やPRMの事後処理（Smoothing）として組み合わせて使用されることが多く、ロボットの移動だけでなくドローンの軌道計画や自動運転車の走行経路最適化にも応用されている [^21][^26]。

---

## 第4章 巨大ネットワークへの挑戦：階層化・前処理技術とゲームAI（2000年代）

2000年代に入り、GPSナビゲーションの普及やオンラインゲームの巨大マップなど、大規模グラフ上での高速経路検索が重要課題となった。従来のダイクストラ法やA\*では数百万〜数千万ノード規模の道路網をリアルタイムで検索するのは困難なため、静的な道路網の特性を利用した「前処理（Preprocessing）」技術が爆発的に発展した。

### 4.1 階層型パスファインディング（HPA\*）

Boteaら（2004年）による**階層型パスファインディング（HPA\*）**は、グリッドマップを粗い区画に分け、高レベルの抽象グラフで大まかな経路を検索し、細部をローカルに詰める手法である。階層を用いることで、大規模マップでも高速な経路応答が可能になる。ゲームAIにおいて特に有用であり、広大なゲームマップにおける多数のNPCのリアルタイム経路計算に貢献した [^8]。

### 4.2 ランドマーク距離ヒューリスティクス（ALT）

Goldbergら（2005年）が提案した**ALTアルゴリズム**は、A\*のヒューリスティック関数を強化する前処理技術である。グラフ上の少数の「ランドマーク」ノードを選択し、各ノードからランドマークまでの最短距離を前処理で計算しておく。クエリ時には三角不等式を利用して、従来のユークリッド距離よりもタイトなヒューリスティック下界を算出する。これにより道路ネットワーク上のA\*探索において、展開ノード数が大幅に削減された [^2]。

### 4.3 探索空間の剪定技術：Arc FlagsとReach

初期の高速化アプローチとして、探索中に不要な枝を刈り取る（Pruning）手法も提案された。

**Arc Flags**はグラフを複数の領域（Region）に分割し、各エッジに「そのエッジを通ってどの領域のゴールに到達できるか」を示すビットフラグを前処理で付与する。クエリ時にはゴールの属する領域に対応するフラグが立っていないエッジを無視することで、探索範囲を劇的に絞り込む [^10]。

**Reach**は各ノードについて、そのノードが「長い最短経路の中継点としてどれほど重要か」を示すReach値を前処理で計算する。近距離の探索ではReach値が小さいノードも考慮するが、長距離の探索ではReach値が高い主要ノードのみを探索対象とすることで効率化を図る [^10]。

### 4.4 縮約階層法（Contraction Hierarchies: CH）

2008年、Geisbergerらによって提案された**Contraction Hierarchies（CH）**は、道路ネットワークの「階層性（Hierarchy）」をアルゴリズム的に定義・利用する画期的な手法であり、現在のルーティングエンジン（OSRM等）における事実上の業界標準となっている [^11][^12]。

#### 4.4.1 ノード縮約とショートカット

CHの前処理フェーズでは、グラフ内の全ノードに重要度の順序（Order）を付け、重要度の低い順にノードをグラフから「取り除く（Contract）」。ノード $v$ を取り除く際、$v$ を経由する最短経路が存在する場合、その連結性を保つために隣接する重要度の高いノード間に「ショートカットエッジ」を追加する [^11]。ショートカットの重みは、取り除かれた経路の重みの総和となる。このプロセスを繰り返すことで、グラフには元のエッジに加え、長距離を一足飛びに移動するショートカットエッジが多数追加され、階層構造が埋め込まれる。

#### 4.4.2 ノード順序付けヒューリスティック

CHの性能（前処理時間、クエリ速度、ショートカット数）は、ノードを縮約する順序に大きく依存する。一般的に用いられるヒューリスティックは「エッジ差分（Edge Difference）」である [^13]。

$$\text{Edge Difference} = (\text{追加されるショートカット数}) - (\text{削除されるエッジ数})$$

この値が小さい（負の数になる）ノードから優先的に縮約することで、グラフの疎性を維持し、探索空間の爆発を防ぐ。また、「縮約済みの隣接ノード数」や「探索空間の深さ」なども考慮される [^13]。

#### 4.4.3 双方向クエリ

クエリ時には、始点からの順方向探索とゴールからの逆方向探索を同時に行う。ただし、通常のダイクストラ法とは異なり、「現在地よりも重要度が高いノードへのエッジのみ」を緩和する [^11]。これにより探索は急速に階層の上位（高速道路のような主要幹線）へと収束し、始点・終点双方からの探索木が最上位層で出会う形となる。この結果、探索空間は数万分の1に圧縮され、マイクロ秒オーダーのクエリが可能となった [^14]。Google Mapsのようなシステムでもミリ秒オーダーで経路クエリに応答できるのは、このCHの技術に負うところが大きい。

### 4.5 ハブラベリング（Hub Labeling）：究極の距離オラクル

CHをさらに理論的に突き詰め、メモリを犠牲にしてクエリ速度を極限まで高めたのが**Hub Labeling（HL）**である [^10]。HLは各ノード $v$ に対して「ハブ（Hub）」と呼ばれる少数の重要ノード集合 $L(v)$ を前処理で計算し保持する。

#### 4.5.1 カバー特性（Cover Property）

HLの核となる概念は「カバー特性」である。これは、任意の2ノード $s, t$ に対し、その最短経路上にあるノード $u$ が必ず両者のラベルに含まれる（$u \in L(s) \cap L(t)$）ことを保証するものである [^10]。この特性により、$s$-$t$ 間の最短距離は以下の単純な式で算出できる：

$$dist(s, t) = \min_{u \in L(s) \cap L(t)} (dist(s, u) + dist(u, t))$$

クエリ時にはグラフ探索（ノードの展開）を一切行わず、単に2つのリスト $L(s)$ と $L(t)$ の共通要素をスキャンするだけで済むため、メモリアクセスの局所性が高く、現代のCPUアーキテクチャにおいて極めて高速に動作する [^15]。

#### 4.5.2 階層的ハブラベリング（HHL）

HLの課題はラベルサイズの肥大化である。単純な実装ではラベルサイズが大きくなりすぎメモリを圧迫する。これを解決するため、CHの縮約過程を利用してラベルを生成する**Hierarchical Hub Labeling（HHL）**が提案された。HHLにより、実用的なメモリ消費量で、CHよりもさらに高速なクエリが実現されている [^15]。

#### 4.5.3 前処理技術の比較

以下の表に、主要な前処理技術の特性を比較する。

| 手法 | アルゴリズム分類 | 前処理コスト | クエリ速度 | メモリ効率 | 特記事項 |
|------|--------------|----------|---------|--------|--------|
| Dijkstra | 探索ベース | なし | 遅い $O(m + n \log n)$ | 高 | 基本、全探索 |
| Bidirectional A\* | 探索ベース | なし | 中（ヒューリスティック依存） | 高 | ゴール指向探索 |
| Arc Flags | 剪定ベース | 高 | 高速 | 中 | 領域分割依存 |
| ALT | 探索ベース+前処理 | 中 | 高速 | 中 | ランドマーク依存 |
| Contraction Hierarchies | 階層ベース | 中 | 非常に高速（μsオーダー） | 高 | 現在の業界標準 |
| Hub Labeling | ラベルベース | 高 | 極めて高速（ns〜μsオーダー） | 低 | メモリ大、最速 |

### 4.6 ジャンプポイント検索（JPS）

ゲーム開発の分野では、グリッドベースのマップに特化した最適化も進んだ。2011年に提案された**ジャンプポイント検索（JPS: Jump Point Search）**は、均一コストのグリッド上の冗長な探索を大胆に省略する手法である [^50]。JPSでは、直線方向に障害物が無い場合に「ジャンプ」して一気に先のノード（経路選択上の分岐点となる「ジャンプポイント」）へ進むことで探索ステップを削減する。JPSはA\*と同じ最適性を保ちながら最大10倍の高速化を達成し [^50]、ゲームAIに組み込まれることで、大規模マップにおけるリアルタイムの多数キャラクター経路探索を実用化した。

### 4.7 複数基準の経路探索とマルチモーダル

交通分野では、経路選択の条件も多様化した。所要時間最短だけでなく、料金最小、景観考慮、あるいは電気自動車の充電を考慮したルートなど**複数基準の経路探索**が求められるようになった [^2]。また、自動車・鉄道・バス・徒歩を組み合わせた**マルチモーダル経路検索**も重要な研究テーマとなっている。

こうした複雑化するニーズに対応するため、マルチクライテリア最適化やラベル設定アルゴリズムの応用（例えばMartinsの多重目的最短路アルゴリズム）が発展した [^2]。現代の交通ルート検索エンジンでは、これらの高度なアルゴリズムに加えリアルタイム交通情報の反映も行われており、非常に高度な経路探索がリアルタイムで実現されている。

---

## 第5章 複雑性の爆発：マルチエージェント経路探索（MAPF）

2010年代以降、Amazon Robotics（旧Kiva Systems）に代表される物流倉庫の自動化により、数百から数千台のロボット群を互いに衝突させることなく効率的に制御する**マルチエージェント経路探索（MAPF: Multi-Agent Path Finding）**が研究の最前線に躍り出た [^27]。

### 5.1 MAPFの定式化と計算困難性

MAPFは、全エージェントの同時状態を考慮すると、エージェント数 $k$ に対して状態空間がグラフサイズの $k$ 乗で増大する（$(|V|)^k$）。この組み合わせ爆発に対し、大きく2つのアプローチが存在する。

**結合手法（Coupled）**は全エージェントを1つの巨大なメタエージェントとしてA\*で解く。Makespan（全体の完了時間）やSum of Costs（各エージェントのコスト総和）の最小化を保証するが、計算量が非現実的に膨大となる [^19]。

**分離手法（Decoupled）**は各エージェントが個別に経路計画し、局所的に衝突を回避する（LRA\*など）。高速だが、デッドロック（すくみ）やライブロック（無限ループ）に陥りやすく、解の質も低い [^19]。

### 5.2 Conflict-Based Search（CBS）：制約による解空間の分割

このジレンマを打破したのが、2012年にSharonらが提案した**Conflict-Based Search（CBS）**である [^28][^31]。CBSは探索を2層に分離する画期的なアプローチを採用した。

1. **低レベル探索**：各エージェントは、他者を無視して個別に最適な経路を計算する（時間 $t$ における位置 $v$ の予約表を参照）
2. **高レベル探索（Conflict Tree）**：エージェント間の経路に衝突（例：エージェント $a_i$ と $a_j$ が時刻 $t$ に場所 $v$ で衝突）が見つかった場合、探索木を分岐させ、新たな「制約（Constraint）」を追加する
   - **左の子ノード**：制約 $\langle a_i, v, t \rangle$（$a_i$ は時刻 $t$ に $v$ を使ってはならない）を追加して再計画
   - **右の子ノード**：制約 $\langle a_j, v, t \rangle$（$a_j$ は時刻 $t$ に $v$ を使ってはならない）を追加して再計画

CBSは、実際に衝突が起きる場所のみに制約を追加するため、疎な環境では結合手法よりも圧倒的に高速に最適解を発見できる [^30][^31]。

### 5.3 CBSの拡張とスケーラビリティの追求

CBSは高密度環境では衝突が頻発し、Conflict Treeが爆発する弱点があった。これを克服するための改良が多数提案されている。

**ICBS（Improved CBS）**はMDD（Multi-Valued Decision Diagrams）を用いて、エージェントの全ての最適経路をコンパクトに表現し、衝突を回避できる代替経路を効率的に探索する [^29]。

**Meta-Agent CBS**は頻繁に衝突するエージェントのペアを検出し、それらを一時的にマージして結合探索を行うハイブリッド手法である [^32]。

**Priority-Based Search（PBS）**は完全な最適性を諦め、エージェント間に優先順位を動的に付与して計画する。優先度の低いエージェントは高いエージェントを避けるように計画する。最適性は失われるが（Bounded Sub-optimal）、数千台規模のエージェントに対しても現実的な時間で解を生成できる [^33][^34]。

これらの研究進展により、MAPFは物流倉庫の自動化から、交通管制、ゲームAIにおける多数NPCの同時制御まで、幅広い応用分野で実用化されつつある [^27][^54]。

---

## 第6章 学習パラダイムへの移行：機械学習との融合（2010年代以降）

近年、深層学習をはじめとする機械学習技術の進展が経路探索アルゴリズムに新たなパラダイムをもたらしている。従来のアルゴリズム的探索の「ルール」を人間が記述するのではなく、データから「学習」させるアプローチが急速に進展している [^3][^48]。

### 6.1 深層強化学習による経路探索

**深層強化学習**（Deep RL）の台頭により、エージェント（ロボットやAI）が試行錯誤を通じて経路選択の方策を自律的に学習することが可能となった [^48]。深層強化学習では経路探索をマルコフ決定過程（MDP）として定式化し、報酬設計によって最短距離や衝突回避などの目的を与えることで、従来のアルゴリズムでは扱いにくい連続状態・部分観測の問題に対処できる。

例えば、地図を事前に与えずセンサ情報だけでゴールに到達する**地図レスナビゲーション（Mapless Navigation）**では、LiDARやカメラ入力から直接モーター指令を出力するEnd-to-Endナビゲーションにおいて、PPO（Proximal Policy Optimization）やDQN（Deep Q-Network）などのアルゴリズムが適用されている [^24][^48]。動的な障害物を含む環境での経路計画においても、深層強化学習エージェントが高い適応性を示している。

もっとも、学習には大量のデータや計算資源が必要であること、学習結果の最適性保証が難しいことなどの課題もある。しかし学習型の経路探索は環境変化への適応に新たな可能性を与えており、近年の研究報告数も急増している [^3][^48]。

### 6.2 値反復ネットワーク（VIN）とNeural A\*

深層学習は経路探索アルゴリズムそのものの高速化や自動化にも利用されている。

**値反復ネットワーク（VIN, 2016年）**はニューラルネットワークの中で価値反復（動的計画法による経路計算）を模倣させ、グリッド迷路の最短経路を推定するモデルである [^7][^24]。VINは畳み込み演算を用いて価値関数の伝播を近似し、経路計画に必要な計算構造をネットワークアーキテクチャに埋め込むことで、汎化能力の高い経路推定を実現した。

**Neural A\***は、A\*アルゴリズム全体を微分可能なモジュールとしてニューラルネットワーク（CNN等）に組み込んだ手法である [^35][^36]。通常のA\*における優先度付きキューの操作やノード展開は離散的で微分不可能だが、Neural A\*ではこれらを軟性近似（Softmax等）することで、エンドツーエンドの学習を可能にした。入力画像（地図）から、人間が通るような「自然な経路」を生成するためのコストマップ（Guidance Map）をCNNが学習し、そのコストマップ上で微分可能A\*が探索を行う。これにより、泥濘地や人混みといった明示的な数値化が難しいコスト要因をデータから自動獲得できるようになった [^35][^36]。

### 6.3 Graph Neural Networks（GNN）による分散協調

MAPFにおいて、各エージェントが局所的な通信のみで全体最適な行動を学習するために、**グラフニューラルネットワーク（GNN）**が利用されている [^37]。

エージェントをノード、通信可能範囲をエッジとするグラフを構築し、GNNを用いて隣接エージェントの情報を集約（Message Passing）する。GNNはグラフ構造を通じて、遠方の混雑状況や将来の衝突リスクを潜在表現として伝播させることができる。これにより、CBSのような集中制御に頼らずとも、分散自律的に高度な協調行動が可能となる [^37][^38]。GNNベースのアプローチはスケーラビリティに優れ、エージェント数が変動する実環境にも適応しやすい利点を持つ。

### 6.4 学習と従来手法のハイブリッド

実ロボットへの適用では、強化学習と従来手法を組み合わせたハイブリッド手法が有効性を示している。例えば、強化学習アルゴリズム（Soft Actor-Criticなど）と動的ウィンドウ法を組み合わせ、ロボットが学習によって局所経路計画の振る舞いを調整することで、動的環境での経路追従性と安全性を向上させた報告がある [^49]。

また、グラフニューラルネットワークを用いてA\*のヒューリスティック関数を学習したり、経路探索問題を微分可能なネットワークに組み込んで学習させる試みも進んでいる。これらは従来ハンドクラフトに頼っていたヒューリスティックや評価関数をデータから自動獲得するものであり、大規模な経路問題での計算効率向上につながる可能性がある。

### 6.5 群知能と進化的アルゴリズム

1980–90年代より、生物の群れに着想を得たメタヒューリスティクス手法が経路問題に適用されてきた。**遺伝的アルゴリズム（GA）**は交叉・変異・選択の操作により経路の集団を進化させ、多峰性のある複雑な経路最適化に有効な結果を示した [^3]。**アリコロニー最適化（ACO）**はアリのフェロモン行動を模倣し、経路の良さに応じてフェロモンを蓄積することで、反復的に経路を改善する。**粒子群最適化（PSO）**は群れの個体がそれぞれの最良位置と群れ全体の最良位置に向かって移動する振る舞いを利用する。

これらは厳密解の保証はないものの、複数エージェントの経路協調（倉庫ロボットの経路計画など）や複数目的の同時最適化、あるいは解空間が極めて複雑な問題において実用的な解を提供する手段として価値を持ち続けている [^3]。

### 6.6 Spiking Neural Networks（SNN）

次世代のハードウェア実装として、脳のスパイク発火モデルを模した**Spiking Neural Networks（SNN）**が注目されている [^40][^41]。SNNを用いたWavefront Plannerは、ニューロンの発火伝播を経路探索に見立てることで、超低消費電力なニューロモーフィックチップ上での高速な経路計画を実現しつつある。SNNベースの経路計画は、従来のGPUベースの深層学習と比較して桁違いに低い消費電力で動作するため、バッテリー制約の厳しいフィールドロボットや小型ドローンへの適用が期待されている [^40][^41]。

---

## 第7章 意味論的ナビゲーション：大規模言語モデル（LLM）による認知的拡張

経路探索の最新のフロンティアは、幾何学的な移動（Geometric Navigation）から、意味論的な行動（Semantic/Cognitive Navigation）への拡張である。従来のアルゴリズムは「座標 $(x, y)$ への最短路」を解くことはできたが、「キッチンに行って、テーブルの上のリンゴを持ってきて」というような抽象的な指示を理解することはできなかった。

### 7.1 LLMによる高レベルタスク計画

大規模言語モデル（LLM）はロボットの「大脳皮質」として機能し、高レベルな推論と計画を担当する [^42][^44]。

**タスク分解**では、「部屋を片付けて」という指示を、「床のゴミを拾う」→「ゴミ箱へ移動する」→「捨てる」といった一連のサブゴールに分解する。**コンテキスト理解**では、ユーザーの曖昧な指示（「あれ取って」）を対話履歴や状況から補完する。**コード生成**では、LLMが直接Pythonコードを生成し、ROS（Robot Operating System）のアクションやAPI（例：`navigate_to("kitchen")`）を呼び出すことで、下位の経路探索アルゴリズム（NavMesh上のA\*やRRT）を制御する [^42][^44]。

このようなLLMの活用により、ロボットは事前にプログラムされたタスクだけでなく、自然言語で記述された多様な指示に柔軟に対応できるようになりつつある [^43][^55]。

### 7.2 Vision-Language Navigation（VLN）

視覚情報と言語情報を統合する**Vision-Language Models（VLM）**（例：CLIP、GPT-4V）の登場により、ロボットは「赤いソファの右側にある観葉植物」といったランドマークベースのナビゲーションが可能となった [^44][^45]。ここでは、経路探索は単なる空間移動ではなく、視覚的な探索（Exploration）と言語的な照合（Grounding）が密接に絡み合ったプロセスとなる。

プロンプトエンジニアリング（Chain-of-Thought）を用いることで、ロボットに「まず周囲を見回し、ソファを探し、その位置関係から植物を特定する」といった推論ステップを踏ませることが、ナビゲーションの成功率を劇的に向上させている [^44]。VLNは家庭用サービスロボットや案内ロボットなど、人間の生活環境で動作するロボットにとって不可欠な技術基盤となりつつある。

---

## 第8章 未来への展望：量子アルゴリズムとニューロシンボリックAI

### 8.1 量子経路探索の可能性と現状

量子コンピューティングの分野では、グローバーの探索アルゴリズムなどを応用した経路探索の高速化が理論的に研究されている [^46]。しかし、最短経路問題（SSSP）に関しては、ダイクストラ法やCHなどの古典アルゴリズムがすでに線形時間に近い、あるいは定数時間に近い（クエリ時）効率を達成しているため、量子優位性（Quantum Advantage）を示すハードルは極めて高い [^46]。

現状では、特定の特殊なグラフ構造や、組み合わせ爆発を起こす巡回セールスマン問題（TSP）の変種などにおいて、量子アニーリングやQAOA（Quantum Approximate Optimization Algorithm）の適用が模索されている段階である [^47]。確率的な交通シナリオにおける時間依存最短路問題など、古典アルゴリズムでは計算コストが極めて高い問題クラスにおいて、量子計算が優位性を発揮する可能性が議論されている [^47]。

### 8.2 ニューロシンボリックAIへの統合

経路探索技術の未来像として、古典的アルゴリズムが持つ「安全性・説明可能性・最適性の保証」と、AIモデルが持つ「柔軟性・汎用性・意味理解」を高度に統合した**ニューロシンボリックAI（Neuro-Symbolic AI）**が注目されている。

例えば、LLMが高レベルの意味論的計画を担い、その結果を従来のA\*やRRT\*が実行可能な幾何学的経路に変換し、さらにGNNや強化学習が動的環境への適応を担うという、多層的なアーキテクチャが構想されている。このような統合により、ロボットは「キッチンへ行って」という自然言語指示を理解し（LLM層）、環境地図上の最適経路を計画し（A\*/CH層）、予期せぬ障害物を回避しながら（RL/DWA層）目的地に到達するという、一貫した自律行動が可能になると期待される。

---

## 結論

経路探索アルゴリズムの発展の歴史を振り返ると、**計算効率の飛躍的向上**と**新たな問題設定への適応**が交互に原動力となってきたことが明らかである。

1950–60年代の基礎研究でグラフ理論に根差した最短経路アルゴリズム（ダイクストラ法、ベルマン–フォード法、フロイド–ワーシャル法）が確立され [^1][^2]、1960年代末にはヒューリスティック探索（A\*）の導入により大規模問題への対応が進んだ [^5][^6]。1980–90年代は動的環境や実時間処理への対応がクローズアップされ、ロボット工学の要請からD\* [^16]やAPF [^3]、DWAといった手法が登場した。

2000年代にはインターネットやGPSの発展で現実世界規模の経路探索が求められ、縮約階層法 [^11]やハブラベリング [^10]といった階層化・前処理技術によって、現実の巨大ネットワークでもミリ秒〜マイクロ秒単位で経路検索が可能となった。同時期にはサンプリングベース手法（PRM、RRT、RRT\*）[^22] が高次元連続空間の動作計画に革命をもたらし、ゲーム分野でもJPS [^50]などの特殊最適化が進んだ。

2010年代以降は、MAPFの研究 [^27][^31] が物流自動化の需要を背景に急速に発展し、CBS系アルゴリズムが大規模マルチエージェント問題への道を切り開いた。さらに機械学習ブームは経路探索にも学習とデータ駆動の概念をもたらし、深層強化学習 [^48]、Neural A\* [^35]、GNN [^37] によって未知の環境で自律的に経路を学習するアプローチが台頭している。そして最新のフロンティアでは、LLMによる意味論的ナビゲーション [^42][^44] が経路探索を「計算」から「認知」へと拡張しつつある。

経路探索の技術変遷は以下の3つの時代に集約できる：

1. **効率化の時代**：A\*、CH、HLによる静的グラフ上での極限までの高速化
2. **適応の時代**：D\*、RRT\*、CBSによる動的・高次元・多エージェント環境への対応
3. **認知の時代**：Neural A\*、GNN、LLMによる意味論的理解と学習能力の獲得

経路探索アルゴリズムは今なお進化を続けており、古典的手法と学習手法の統合、量子計算を利用した高速経路探索の可能性、さらにはニューロシンボリックAIによる次世代自律移動システムの実現まで模索されている。経路探索問題は普遍的かつ実用的なテーマであり続けるため、そのアルゴリズムの系譜を理解することは、今後のさらなる発展に向けても重要であろう。経路探索はもはや単なるアルゴリズムの問題ではなく、物理世界と知能を結ぶインターフェースそのものへと進化しているのである。

---

## 主要アルゴリズム年表

| 年代 | アルゴリズム | 特徴・進歩 | 主な応用分野 |
|:---|:---|:---|:---|
| 1958年 | ベルマン–フォード法 | 負辺を含む単一始点最短路（辺の反復緩和） | 負コスト弧を含む経路計画 [^2] |
| 1959年 | ダイクストラ法 | 重み付きグラフの単一始点最短路（貪欲法） | ネットワーク通信路制御、交通経路探索 [^1][^2] |
| 1962年 | フロイド–ワーシャル法 | 全頂点対間最短経路の一括計算（動的計画法） | 小規模グラフの全経路解析 [^2] |
| 1968年 | A\*アルゴリズム | ヒューリスティックによる最良優先探索 | ゲームAI、地図ナビゲーション [^5][^6] |
| 1985年 | 人工ポテンシャル場法 | 力場による高速な局所障害物回避 | 移動ロボットの障害物回避 [^3] |
| 1994年 | D\*アルゴリズム | 動的環境での経路再計画（増分探索） | 火星探査ローバー、モバイルロボット [^16] |
| 1996年 | PRM | ランダムサンプルによるロードマップ構築 | ロボットアームの動作計画 [^21] |
| 1998年 | RRT | ランダム木による高速経路探索 | 高次元プランニング [^6] |
| 2002年 | D\* Lite | D\*の簡素化版（LPA\*ベース） | グリッド上の動的経路探索 [^16] |
| 2005年 | ALT | ランドマーク距離によるA\*高速化 | 道路ネットワーク探索 [^2] |
| 2008年 | Contraction Hierarchies | ノード縮約による階層的高速探索 | Google Maps等の経路検索 [^11] |
| 2011年 | RRT\* | RRTの改良版（漸近的最適性の保証） | 自動運転、ドローン [^22] |
| 2011年 | ジャンプポイント検索 | グリッド上の対称性削減によるA\*高速化 | 2Dグリッドゲーム（A\*の10倍高速）[^50] |
| 2012年 | CBS | 制約ベースのマルチエージェント経路探索 | 物流倉庫の自動化 [^31] |
| 2016年 | VIN | 価値反復の微分可能な近似 | グリッド迷路の経路推定 |
| 2021年 | Neural A\* | A\*の微分可能化と学習可能コストマップ | 意味論的コスト考慮の経路計画 [^35] |
| 2020年代 | LLM + VLN | 自然言語・視覚情報による意味論的ナビゲーション | 家庭用ロボット、サービスロボット [^42][^44] |

---

## 参考文献

[^1]: "Dijkstra's algorithm", Wikipedia. https://en.wikipedia.org/wiki/Dijkstra%27s_algorithm

[^2]: Pan, W. et al., "A Discussion on the Evolution of the Pathfinding Algorithms", Preprints.org, 2020. https://www.preprints.org/manuscript/202008.0627/v1/download

[^3]: Miao, Z. et al., "A Comprehensive Review of Path-Planning Algorithms for Planetary Rover Exploration", *Remote Sensing*, vol. 17, no. 11, 2025. https://www.mdpi.com/2072-4292/17/11/1924

[^4]: "Pathfinding", Wikipedia. https://en.wikipedia.org/wiki/Pathfinding

[^5]: Patel, A., "Introduction to A\*", Stanford CS Theory. http://theory.stanford.edu/~amitp/GameProgramming/AStarComparison.html

[^6]: "Robotic Path Planning — Path Planning", MIT fab.cba. https://fab.cba.mit.edu/classes/865.21/topics/path_planning/robotic.html

[^7]: Wang, L., "Pathfinding and Reinforcement Learning: A Journey Through History and Fundamentals", Medium. https://medium.com/@lingfengw26/pathfinding-and-reinforcement-learning-a-journey-through-history-and-fundamentals-f594cd8e72a2

[^8]: "A Review of Pathfinding in Game Development", ResearchGate, 2022. https://www.researchgate.net/publication/362493616_A_Review_of_Pathfinding_in_Game_Development

[^9]: "Video Game Pathfinding and Improvements to Discrete Search on Grid-based Maps", University of Pretoria. https://repository.up.ac.za/bitstreams/96b581e5-e8a4-4366-b10d-881e8159231a/download

[^10]: Abraham, I. et al., "A Hub-Based Labeling Algorithm for Shortest Paths on Road Networks", Microsoft Research, 2010. https://www.microsoft.com/en-us/research/wp-content/uploads/2010/12/HL-TR.pdf

[^11]: "Contraction hierarchies", Wikipedia. https://en.wikipedia.org/wiki/Contraction_hierarchies

[^12]: Lazarsfeld, J., "Core Components of CH — Contraction Hierarchies Guide". https://jlazarsfeld.github.io/ch.150.project/sections/7-ch-overview/

[^13]: "Understanding Contraction Hierarchies", GIS Stack Exchange. https://gis.stackexchange.com/questions/206495/understanding-contraction-hierarchies

[^14]: Shen, B., "Path Planning in Road Network". https://bojie-shen.com/research/roadnetwork

[^15]: Abraham, I. et al., "Hierarchical Hub Labelings for Shortest Paths". https://renatowerneck.wordpress.com/wp-content/uploads/2016/06/adgw12-hierarchical.pdf

[^16]: "Prioritized Anytime Dynamic A\* Path Planning for Multi-Agent Vehicles in Heterogeneous Traffic". https://d-nb.info/1299698808/34

[^17]: "How do the state-of-the-art pathfinding algorithms for changing graphs (D\*, D\*-Lite, LPA\*, etc) differ?", CS Theory Stack Exchange. https://cstheory.stackexchange.com/questions/11855/how-do-the-state-of-the-art-pathfinding-algorithms-for-changing-graphs-d-d-l

[^18]: "Path-Planning Algorithms: A Comparative Study between A\* and D\* Lite", Miko.ai. https://engineering.miko.ai/path-planning-algorithms-a-comparative-study-between-a-and-d-lite-01133b28b8b4

[^19]: "Comparison of Pathfinding Algorithms in Dynamic and Congested Environments", KTH. https://kth.diva-portal.org/smash/get/diva2:1985736/FULLTEXT01.pdf

[^20]: "Implementation of D\* Lite Algorithm for Dynamic Pathfinding in a Street Environment", ResearchGate. https://www.researchgate.net/publication/395552314_Implementation_of_D_Lite_Algorithm_for_Dynamic_Pathfinding_in_a_Street_Environment

[^21]: "Robot motion planning benchmarking and optimization through motion planning pipeline", White Rose Research. https://eprints.whiterose.ac.uk/id/eprint/234509/1/CASE21_0118_MS.pdf

[^22]: "Comparative Analysis of Hybrid A\* and RRT\* Algorithms and Optimizing the RRT\* Algorithm in Autonomous Maze Navigation", ResearchGate. https://www.researchgate.net/publication/383100978

[^23]: "Research on Autonomous Vehicle Path Planning Based on Improved RRT\* Algorithm and Artificial Potential Field Method", *Sensors*, vol. 24, no. 12, 2024. https://www.mdpi.com/1424-8220/24/12/3899

[^24]: "Comparative Analysis of Classical and Machine Learning Pathfinding Approaches", JagWorks, University of South Alabama. https://jagworks.southalabama.edu/honors_college_theses/113/

[^25]: "State Lattice-based Motion Planning for Autonomous On-Road Driving", Freie Universität Berlin. https://refubium.fu-berlin.de/bitstream/fub188/3043/1/main.pdf

[^26]: "CHOMP: Covariant Hamiltonian Optimization for Motion Planning", Carnegie Mellon University Robotics Institute. https://www.ri.cmu.edu/pub_files/2013/5/CHOMP_IJRR.pdf

[^27]: "Lifelong Multi-Agent Path Finding in Large-Scale Warehouses", *Proceedings of the AAAI Conference on Artificial Intelligence*, 2021. https://ojs.aaai.org/index.php/AAAI/article/view/17344

[^28]: "Multi-agent Path Planning Based on Conflict-Based Search (CBS) Variations for Heterogeneous Robots", Diva-Portal. https://www.diva-portal.org/smash/get/diva2:1945599/FULLTEXT01.pdf

[^29]: "ICBS: Improved Conflict-Based Search Algorithm for Multi-Agent Pathfinding", *Proceedings of IJCAI*, 2015. https://www.ijcai.org/Proceedings/15/Papers/110.pdf

[^30]: "Learning to Resolve Conflicts for Multi-Agent Path Finding with Conflict-Based Search", *Proceedings of AAAI*, 2021. http://idm-lab.org/bib/abstracts/papers/aaai21c.pdf

[^31]: "Conflict-Based Search For Optimal Multi-Agent Path Finding", *Proceedings of AAAI*. https://cdn.aaai.org/ojs/8140/8140-13-11667-1-2-20201228.pdf

[^32]: polinko13/CBS: CBS, MA-CBS algorithms, GitHub. https://github.com/polinko13/CBS

[^33]: "Ensembling Prioritized Hybrid Policies for Multi-agent Pathfinding", arXiv, 2024. https://arxiv.org/html/2403.07559v2

[^34]: "Searching with Consistent Prioritization for Multi-Agent Path Finding", *Proceedings of AAAI*, 2019. https://www.cs.sfu.ca/~hangma/pub/aaai19a.pdf

[^35]: Taniai, T., "Path Planning using Neural A\* Search (ICML 2021)", Medium, OMRON SINIC X. https://medium.com/sinicx/path-planning-using-neural-a-search-icml-2021-ecc6f2e71b1f

[^36]: "Path Planning using Neural A\* Search", OMRON SINIC X. https://omron-sinicx.github.io/neural-astar/

[^37]: "Optimizing Crowd-Aware Multi-Agent Path Finding through Local Broadcasting with Graph Neural Networks", arXiv, 2023. https://arxiv.org/html/2309.10275v2

[^38]: "Challenges and Opportunities in Deep Reinforcement Learning With Graph Neural Networks: A Comprehensive Review", *IEEE Transactions on Neural Networks and Learning Systems*, 2023. https://ieeexplore.ieee.org/iel7/5962385/6104215/10161704.pdf

[^39]: "A Survey on Reinforcement Learning-Based Multi-Agent Path Planning", ResearchGate, 2024. https://www.researchgate.net/publication/395361295

[^40]: "A Survey of Robotics Control Based on Learning-Inspired Spiking Neural Networks", *Frontiers in Neurorobotics*, 2018. https://www.frontiersin.org/journals/neurorobotics/articles/10.3389/fnbot.2018.00035/full

[^41]: "A Rapid Adapting and Continual Learning Spiking Neural Network Path Planning Algorithm for Mobile Robots", arXiv, 2024. https://arxiv.org/html/2404.15524v1

[^42]: "Large Language Models for Robotics: A Survey", arXiv, 2023. https://arxiv.org/html/2311.07226v2

[^43]: "A Survey on Large Language Models for Automated Planning", arXiv, 2025. https://arxiv.org/html/2502.12435v1

[^44]: "Integrating large language models for intuitive robot navigation", *PubMed Central*, 2024. https://pmc.ncbi.nlm.nih.gov/articles/PMC12444764/

[^45]: "Recent Advances in Robot Navigation via Large Language Models: A Review", ResearchGate, 2024. https://www.researchgate.net/publication/384537380

[^46]: "Advances in quantum algorithms for the shortest path problem", arXiv, 2024. https://arxiv.org/abs/2408.10427

[^47]: "Quantum computing to solve scenario-based stochastic time-dependent shortest path routing", *Transportation Research Part C*, 2023. https://www.tandfonline.com/doi/full/10.1080/19427867.2023.2238461

[^48]: "The Emergence of Deep Reinforcement Learning for Path Planning", arXiv, 2025. https://arxiv.org/html/2507.15469v1

[^49]: "Deep reinforcement learning-based local path planning in dynamic environments for mobile robot", *Journal of King Saud University — Computer and Information Sciences*, 2024. https://www.sciencedirect.com/science/article/pii/S1319157824003434

[^50]: "Jump point search", Wikipedia. https://en.wikipedia.org/wiki/Jump_point_search

[^51]: Li, J. et al., "An Experimental Study on Hub Labeling based Shortest Path Algorithms", *Proceedings of the VLDB Endowment*, vol. 11, 2017. http://www.vldb.org/pvldb/vol11/p445-li.pdf

[^52]: "Algorithms for Hub Label Optimization", *Proceedings of ICALP*. https://viswa.engin.umich.edu/wp-content/uploads/sites/169/2014/08/ICALP-BGGN-proc.pdf

[^53]: "Hub Labels: Theory and Practice", Werneck, R. https://renatowerneck.wordpress.com/wp-content/uploads/2016/06/dgsw14-hl-approx.pdf

[^54]: "Problem Compilation for Multi-Agent Path Finding: a Survey", *Proceedings of IJCAI*, 2022. https://www.ijcai.org/proceedings/2022/0783.pdf

[^55]: "A Survey of Robot Intelligence with Large Language Models", *Applied Sciences*, vol. 14, no. 19, 2024. https://www.mdpi.com/2076-3417/14/19/8868
