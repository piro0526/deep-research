# 2026年ジェネレーティブAI技術・市場動向に関する包括的調査報告書

## 1. エグゼクティブサマリー

2026年2月現在、ジェネレーティブAI（生成AI）の技術的景観は、実験的な「探索」のフェーズから、産業実装と国家安全保障を賭けた「主権（Sovereignty）」のフェーズへと完全に移行した [^1]。2023年から2024年にかけての熱狂的な「AIエバンジェリズム（伝道）」の時代は終わりを告げ、現在は実用性、コスト対効果、そして制御可能性を厳密に問う「AI評価（Evaluation）」の時代に突入している。

本報告書は、テキスト（大規模言語モデル）、画像、動画、音声・音楽の各モダリティにおける主要な生成モデルについて、API提供型のクローズドモデルからオープンウェイト（オープンソース）モデルまでを網羅的に調査したものである。各モデルの提供元、提供形態、技術的特徴、商用利用の可否を整理し、グローバルな覇権を争う米国勢（OpenAI、Google、Anthropic、Meta）と、経済安全保障の観点から急速に国産モデルの整備を進める日本勢（SoftBank、NTT、NEC、Rakuten、Sakana AIなど）の動向を対比させながら詳細に分析する。

2026年初頭の市場を規定する主要なトレンドは以下の通りである [^1] [^2]。

1. **知能の二極化と「System 2」の実装**: 瞬発的な応答を行うモデル（System 1）と、推論時に計算リソースを費やして複雑な思考を行うモデル（System 2）の役割分担が明確化した。OpenAIのGPT-5.2やMoonshot AIのKimi K2 Thinkingなどが、数学やコーディングにおいて人間を凌駕するスコアを記録している [^2] [^3]。
2. **「AI主権」と国産モデルの台頭**: 日本では、経済産業省主導のGENIACプロジェクト等を背景に [^4]、SoftBankの「Sarashina」やNTTの「tsuzumi」など、日本語処理能力とデータ主権に特化したモデルが相次いで実用化された [^5] [^6]。これらはグローバルモデルとの性能差を縮めつつ、セキュリティとコスト効率で差別化を図っている。
3. **動画生成の物理シミュレーション化**: OpenAIのSora 2 [^7]、GoogleのVeo 3.1 [^8]、そしてAlibabaのWan 2.6 [^9] の登場により、動画生成は単なるピクセルの変形から、物理法則とキャラクターの一貫性を保持した「世界シミュレーション」へと進化した。特にオープンソースモデルが商用レベルに達したことは、クリエイティブ産業に破壊的な影響を与えている [^10]。
4. **オープンウェイトの性能均衡**: MetaのLlama 4やBlack Forest LabsのFLUX.2が証明したように [^11]、オープンウェイトモデルがプロプライエタリ（クローズド）モデルの性能に並ぶ、あるいは凌駕する事例が常態化した。これにより、企業はAPI依存のリスクを回避し、自社インフラで高度なAIを運用する選択肢を現実的に得ている。
5. **マルチモーダルの標準化**: テキスト・画像・音声・動画を単一のモデルでシームレスに理解・生成する「マルチモーダルネイティブ」設計が標準となった。Google Geminiシリーズがその先駆であり [^12]、各社が追随している。

---

## 2. 大規模言語モデル（LLM）：テキスト生成の最前線

大規模言語モデル（LLM）は、チャットボット、コンテンツ作成、コーディング支援、複雑な推論など、テキスト生成の中核を担う。2026年のLLM市場は、汎用的な超巨大モデルをAPIで提供する「クローズド」陣営と、特定のタスクや効率性を追求しモデル加重を公開する「オープン」陣営の競争が激化している。また、モデルの評価軸はパラメータ数から、「推論密度（Reasoning Density）」と「コンテキスト処理能力」へとシフトしている [^2] [^3]。

### 2.1 プロプライエタリ（クローズド）モデルの進化

米国を中心とする巨大テック企業は、依然として最高性能のモデルをAPI経由で提供し、サブスクリプションおよび従量課金モデルでの収益化を図っている。

#### 2.1.1 OpenAI: GPT-4からGPT-5.2への進化

OpenAIは生成AIの商用化を牽引した企業であり、2026年初頭において**GPT-5**ファミリーを展開し、市場のリーダーシップを維持している。

**GPT-4（2023年）** は、テキストおよび画像を入力として受け付けるマルチモーダル対応の汎用LLMとして登場し、人間レベルの試験スコアを達成した [^13]。強力な推論力と創造的文章力を持ち、ChatGPTおよびAzure OpenAI API経由で広く提供された。出力はユーザーに帰属し、商用利用が可能である [^14]。GPT-4はLLMの実用性を証明し、企業導入を加速させた画期的なモデルであった。

**GPT-5（2025年8月一般公開）** は、GPT-4からの段階的改善として、コーディング・数学能力がさらに向上したマルチモーダルモデルである [^15]。API経由およびChatGPTアプリから利用可能なプロプライエタリサービスとして提供されている [^16]。

**GPT-5.2（2026年最新フラッグシップ）** は、従来のGPT-4アーキテクチャから大幅な進化を遂げた [^2] [^3]。特に注目すべきは以下の点である。

- **学術推論**: 生物学、物理学、化学の難問を含むベンチマーク「GPQA Diamond」において**92.4%**という驚異的なスコアを記録した [^2]。
- **数学的推論**: 高校数学の競技レベルである「AIME 2025」では正答率**100%**を達成しており [^3]、論理的推論におけるハルシネーション（幻覚）が実用上無視できるレベルまで低減されていることが示唆される。
- **推論アーキテクチャ**: 推論時計算（test-time compute）を組み込んだアーキテクチャ（旧o1/o3シリーズの流れを汲む）により、モデルは回答を出力する前に内部で「思考」のプロセスを経る。これによりコーディングや複雑な計画立案能力が飛躍的に向上した。
- **コンテキストウィンドウ**: 40万トークン（400k）のコンテキストウィンドウをサポートし、膨大なドキュメントの一括処理が可能である [^2]。
- **商用利用**: OpenAIのAPI利用規約に基づき商用利用が可能であり、出力はユーザーに帰属する [^14]。

#### 2.1.2 Google DeepMind: PaLM 2からGemini 3への進化

Googleは一貫してマルチモーダルAIのリーダーシップを追求しており、モデルアーキテクチャを段階的に進化させてきた。

**PaLM 2（2023年）** は、Google Bardを支える多言語LLMとして登場した。論理・コーディング能力が向上し、Google Workspaceのスマート機能を駆動した [^17]。Google Cloud Vertex AI経由でビジネス向けAPIが提供された。

**Gemini 2.0（2024年）** は、「エージェント時代」のための次世代モデルとして発表された。ネイティブ画像・音声出力を含む**マルチモーダル**対応とツール使用能力を備え、自律的タスクエージェント向けに設計された [^12]。

**Gemini 3 Pro（2026年最新フラッグシップ）** は、「コンテキスト容量」の競争において他社を圧倒している [^2] [^3]。

- **1000万トークンの衝撃**: 最大**1000万トークン（10M）**という桁違いのコンテキストウィンドウを実現した [^2]。これにより、企業の全コードベース、過去数十年の法的文書、あるいは長時間の動画データを一度のプロンプトに入力し、検索（RAG）に頼ることなく完全な想起（Recall）を行うことが可能となった。
- **マルチモーダルネイティブ**: テキスト、画像、音声、動画を単一のモデルでシームレスに理解・生成する。特に多言語推論（MMMLU）では91.8%のスコアを記録し、言語の壁を超えた推論能力を示している [^3]。
- **Humanity's Last Exam**: 2024年以前のモデルでは回答不可能とされた超難問ベンチマーク「Humanity's Last Exam」において、45.8%で首位を獲得しており [^3]、未知の領域に対する汎用的な問題解決能力の高さが際立っている。
- **商用利用**: Google Cloud API（Vertex AI）経由でビジネス利用が可能。

#### 2.1.3 Anthropic: Claude 2からClaude 4への進化

Anthropicは「安全性」と「制御可能性」を最大の差別化要因として、企業向けAIアシスタントの開発に注力してきた。

**Claude 2（2023年）** は、フレンドリーなアシスタントLLMとして登場した。長文書向けに10万トークンという当時としては大きなコンテキストを持ち、コーディングと推論に優れ、より安全なアラインメントを実現していた [^18]。ビジネスAPI経由での商用利用が可能であった [^18]。

**Claude 4ファミリー（2026年）** は、企業の業務システムに組み込む「エージェント」としての信頼性と操作性を重視して展開されている [^2]。

- **自律コーディング能力**: **Claude Sonnet 4.5**は、GitHubのissue（課題）を自律的に解決する能力を測る「SWE-bench」において**82.0%**という業界最高水準のスコアを記録している [^2] [^3]。これは、人間のエンジニアの監督下であれば、多くのバグ修正や機能追加をAIが単独で完遂できることを意味し、ソフトウェア開発の現場に革命をもたらしている。
- **安全性とConstitutional AI**: 企業利用を前提とした「Constitutional AI（憲法AI）」のアプローチにより、不適切な出力やバイアスを抑制し、コンプライアンス遵守が求められる金融・医療分野での採用が進んでいる。
- **コンテキストウィンドウ**: 200kトークンのコンテキストをサポートする [^2]。
- **商用利用**: ビジネスAPI経由での商用利用が可能。出力はユーザーに帰属する [^19]。

#### 2.1.4 xAI: Grok 4

Elon Muskが設立したxAIの**Grok 4**は、X（旧Twitter）プラットフォームのリアルタイムデータへのアクセスを強みとしている [^2]。

- **推論能力**: GPQA Diamondで87.5%、SWE-benchで75.0%を記録しており、フロンティアモデルの一角を占める [^2] [^3]。
- **コンテキストウィンドウ**: 256kトークンをサポート [^2]。
- **リアルタイム情報**: ソーシャルメディアの最新トレンドやニュースをリアルタイムで反映した回答を生成できる点が独自の強みである。

#### 2.1.5 エンタープライズ特化型プレイヤー

大手テック企業以外にも、企業向けに特化したLLMを提供するスタートアップが存在する。

**Cohere Command（2024年〜）**: カナダのCohereが開発する企業向けLLMファミリー。最新のCommand Aモデル（111Bパラメータ）は、ビジネスタスクに最適化されており、多言語対応、256kコンテキスト、検索拡張生成（RAG）、ツール使用機能を備える [^20]。プライベートモデルホスティング（自社サーバーへのデプロイ）を提供することで、データ主権を重視する企業のニーズに応えている。有料API/プラットフォーム経由で商用利用が可能である（オープンウェイト版は研究専用、CC BY-NCライセンス）[^20]。

**AI21 Labs Jurassic-2（2023年〜）**: イスラエルのAI21 Labsが開発する英語中心（多言語対応あり）のLLM。汎用テキスト生成に加え、要約、言い換えなどのタスク特化APIを提供する [^21]。容易なカスタマイズを重視しており、商用利用向けに設計されている。自社API（AI21 Studio）およびAWS Bedrock経由で提供されている [^21]。

### 2.2 オープンウェイト（オープンソース）エコシステムの成熟

2026年において、「オープンモデルはクローズドモデルに劣る」という常識は過去のものとなった。Metaをはじめとする企業や研究機関が公開するモデルは、特定のタスクにおいてはAPIモデルを凌駕する性能を発揮している。オープンウェイトモデルは、企業に自社インフラでの運用というAPI依存からの脱却を可能にし、エコシステム全体の技術底上げに貢献している。

#### 2.2.1 Meta: Llama 2からLlama 4への進化

Metaの「オープンアプローチ」はLLMエコシステムの発展を牽引してきた。

**Llama 2（2023年）** は、7B〜70Bパラメータのオープンソースモデルファミリーとして、汎用チャットとコーディングに優れた性能を発揮した [^22]。研究・商用利用のために無料提供され（Metaのライセンスに基づき、非常に大規模な配布者を除き商用利用が許可）[^22]、世界中の開発者がファインチューニングのベースモデルとして採用し、オープンLLMの民主化を加速させた。

**Llama 4シリーズ（2026年最新）** は、世界のオープンソースAIエコシステムの事実上の基盤（デファクトスタンダード）となっている [^2]。

- **圧倒的な推論速度**: **Llama 4 Scout**は、最適化されたハードウェア上で毎秒**2,600**トークンという驚異的な生成速度を実現している [^2]。この低レイテンシ特性は、リアルタイム翻訳や音声対話エージェントなど、即時性が求められるアプリケーションにとって不可欠な要素である。
- **コンテキストウィンドウ**: 10Mトークンをサポートし、Gemini 3 Proに匹敵する [^2]。
- **派生モデルの爆発的普及**: ウェイトが公開されていることで、世界中の企業や研究所がこれをベースにドメイン特化型モデル（医療用、法律用、各国の言語特化版など）を開発しており、エコシステム全体の技術底上げに貢献している。

#### 2.2.2 Moonshot AI（中国）: Kimi K2 Thinking

中国のMoonshot AIが開発した**Kimi K2 Thinking**は、オープンウェイトモデルでありながら、OpenAIの最新モデルに匹敵する推論能力を持つことで世界に衝撃を与えた [^3]。

- **推論能力の証明**: 「Humanity's Last Exam」ベンチマークにおいて、GPT-5（35.2%）を上回る44.9%を記録し、Gemini 3 Proに次ぐ世界2位の座を獲得した [^3]。また、高校数学（AIME 2025）でも99.1%の正答率を誇る [^3]。
- **コンテキストウィンドウ**: 256kトークンをサポート。
- **アジア発のイノベーション**: これまでシリコンバレー独占と思われていた「思考型（Reasoning）」モデルの開発において、アジアのスタートアップが最先端に到達したことは、地政学的にも重要な意味を持つ。

#### 2.2.3 DeepSeek（中国）

**DeepSeek-R1**など、推論コストの極小化に成功したモデルを提供。100万入力トークンあたり0.55ドルという低コスト運用を可能にし、API利用料の価格破壊を引き起こしている [^2]。コスト効率の面でフロンティアモデルに対する強力な代替手段を提示している。

#### 2.2.4 Mistral（フランス）

エッジデバイスでの動作を想定した軽量かつ高性能なMoE（Mixture of Experts）モデルを引き続き提供し、欧州市場での存在感を維持している。EU域内でのデータ処理を重視する欧州企業にとって、米国・中国以外の選択肢として重要な位置を占める。

#### 2.2.5 初期のオープンウェイトモデル

現在のオープンLLMエコシステムの基盤を築いた先駆的モデルとして、以下が挙げられる。

**BLOOM（2022年、BigScience/Hugging Face）**: 176Bパラメータの大規模多言語LLMで、研究コラボレーションにより学習された。多言語での研究・コンテンツ生成に有用であり、**RAILライセンス**に基づき、使用制限付き（違法・有害利用禁止）で商用利用が許可されている [^23]。大規模な国際共同研究によるモデル開発の先駆的事例である。

**Falcon 40B（2023年、TII UAE）**: アラブ首長国連邦のTII（Technology Innovation Institute）が開発した40Bパラメータ（7B/180Bバリアントあり）のオープンLLM。チャットとQAの性能に優れ、推論効率に最適化されている。**Apache 2.0ライセンス**により、商用アプリケーションに完全に無料で利用可能である点が特徴であった [^24]。

### 2.3 日本の「AI主権」戦略と国産生成モデルの全貌

2026年の日本市場における最大の特徴は、経済産業省の「GENIAC（Generative AI Accelerator Challenge）」プロジェクト等の支援を受け [^4]、国内企業が「ソブリンAI（Sovereign AI）」、すなわち国家主権に基づいたAIインフラとモデルの構築に成功したことである [^25]。これにより、機密性の高いデータを海外サーバーに出すことなく、国内で高度な処理を行う体制が整いつつある。

#### 2.3.1 SoftBank: 通信インフラとAIの完全融合

SoftBankは、AIを単なるソフトウェアではなく、通信インフラの一部として統合する戦略を推進している [^5]。

- **Sarashina（更科）**: 子会社であるSB Intuitionsが開発した国産LLM。日本語特有の商習慣や文化、言い回しに特化して学習されており、汎用モデルでは捉えきれないニュアンスの理解に優れる。
- **Large Telecom Model (LTM)**: 2025年後半に「Sarashina」を統合し、通信業界特化型の基盤モデルへと進化した [^5]。
    - **機能**: ネットワークの設計、管理、運用を自動化する。例えば、花火大会などのイベント時の人流を予測し、基地局の周波数帯域を最適化する作業において、従来数日かかっていた計画策定を数分で完了させ、90%以上の予測精度を実現している [^5]。
    - **データ主権**: 学習から推論までをSoftBankの国内データセンターで完結させることで、通信ログなどの極めて機密性の高いデータを国内に留置（データレジデンシー）することを保証している [^5]。
    - **推論能力**: 2025年末のアップデートで、Chain of Thought (CoT)や強化学習を取り入れ、電波伝搬シミュレーションなどの数学的推論能力が強化された。

#### 2.3.2 NTT: 省電力・軽量化による「tsuzumi」の社会実装

NTTは、巨大化するAIのエネルギー消費問題に対する回答として、軽量かつ高性能なモデル「tsuzumi」を展開している [^6]。

- **tsuzumi 2**: 2025年後半にリリースされた最新版は、単一のGPUで動作するように設計されている [^6]。GPT-5のような巨大モデルがクラスター単位のGPUを必要とするのに対し、圧倒的な運用コストと電力効率の優位性を持つ。
- **性能と用途**: 軽量でありながら、日本語処理能力（MT-bench）においてはGPT-3.5やGPT-4クラスに匹敵する性能を持つ [^6]。主な用途は、病院の電子カルテ解析や金融機関の稟議書作成など、データをクラウドに出せない「オンプレミス」環境での利用である。
- **マルチモーダル対応**: 図表や写真を含むドキュメントの理解能力を有しており、紙文化が残る日本の業務改革（DX）に適合している。

#### 2.3.3 NEC:「cotomi」による高速化とエージェント連携

NECは、ビジネスの現場での「速度」と「連携」に焦点を当てた開発を行っている [^26] [^27]。

- **圧倒的な推論速度**: 「cotomi」シリーズは、独自のアーキテクチャと学習手法により、同等性能のグローバルモデルと比較して**10倍**以上の推論速度を実現しているとされる [^26]。これにより、リアルタイム性が求められるコンタクトセンターや製造ラインの自動化での採用が進んでいる。
- **NEC BluStellarとMCP対応**: NECのDXプラットフォーム「BluStellar」の中核技術として位置づけられており、Model Context Protocol (MCP)に対応している [^27]。これにより、cotomiは単に質問に答えるだけでなく、社内のデータベースやツールを自律的に選択し、タスクを計画・実行する「エージェント」として機能する。
- **マルチモーダル**: 2026年モデルでは、テキストだけでなく、画像や動画の解析・生成能力も強化され、製造現場での異常検知や報告書作成に応用されている。

#### 2.3.4 Rakuten:「Rakuten AI 3.0」とオープン戦略

Rakutenは、自社の持つ膨大なEコマースデータを武器にしつつ、成果をオープンソースコミュニティに還元する独自路線を歩んでいる [^28]。

- **MoEアーキテクチャ**: 最新の「Rakuten AI 3.0」は、総パラメータ数約7000億（700B）のMixture of Experts (MoE)モデルである。推論時にはトークンあたり約400億（40B）パラメータのみを活性化させることで、高性能と経済性を両立させている [^28]。
- **コスト削減**: 従来のフロンティアモデルと比較して、トークンあたりのコストを最大90%削減することに成功しており、楽天エコシステム内での大規模展開を可能にしている [^28]。
- **オープンウェイト**: 特筆すべきは、この高性能モデルのウェイトを**2026年春に公開する計画**である点だ。これは日本のAI開発コミュニティにとって巨大な資産となり、国内のAI研究を加速させる要因となる。日本語MT-Benchスコアは8.88を記録し、GPT-4o（8.67）を上回る日本語能力を示している [^28]。

#### 2.3.5 Fujitsu: 公共・エンタープライズ特化の「Takane」

Fujitsuは、カナダのCohere社との共同開発を通じて、日本語に特化した「Takane」LLMを開発し、行政や大企業向けのサービスを展開している [^29]。

- **行政DX**: 2025年から2026年にかけて実施された中央省庁での実証実験において、「Takane」はパブリックコメント（意見公募）の分類と要約を自動化し、法案の条文との照合を高精度で行うことに成功した [^29]。これは、AIによる「Evidence-Based Policy Making (EBPM)」の実践例として注目されている。
- **インフラ**: 理化学研究所の次世代スパコン「FugakuNEXT」およびFujitsuのArmベースCPU「MONAKA-X」を活用し、ハードウェアレベルからの国産化と自律性を追求している。

#### 2.3.6 Sakana AI: 進化計算によるモデル構築と「AIコンステレーション」

元Googleの研究者らが東京で創業したSakana AIは、計算資源を大量消費する従来の学習手法とは異なるアプローチで世界的な注目を集めている [^30]。

- **Evolutionary Model Merge**: 既存の異なるオープンソースモデル（Shisa、Mistralなど）を、進化計算アルゴリズムを用いて自動的に融合・最適化し、新たな高性能モデル「EvoLLM-JP」などを生成する技術を確立した [^30]。これにより、莫大な計算コストをかけずに高性能な日本語モデルを開発可能にした。
- **AIコンステレーション**: 単一の巨大モデルですべてを解決するのではなく、複数の小型で多様なAIモデルが協力して問題を解決する「AIコンステレーション」構想を提唱し、NTTと共同研究を進めている [^31]。
- **科学的発見の自動化**: 「The AI Scientist」プロジェクトでは、論文のアイデア出しから実験、執筆、査読までをAIのみで完結させるシステムを発表し、科学研究のプロセスそのものを変革しようとしている。

### 2.4 2026年初頭における主要LLMベンチマーク比較

以下の表は、主要モデルの性能を比較したものである [^2] [^3]。

| モデル名 | 提供形態 | 開発元 | 推論能力 (GPQA Diamond) | コーディング (SWE-bench) | 数学 (AIME 2025) | コンテキスト | 特記事項 |
|---|---|---|---|---|---|---|---|
| **GPT-5.2** | API | OpenAI | 92.4% | 80.0% | **100%** | 400k | 学術推論・数学で世界最高峰 |
| **Gemini 3 Pro** | API | Google | 91.9% | 76.2% | **100%** | 10M | 圧倒的なコンテキスト容量 |
| **Claude Sonnet 4.5** | API | Anthropic | N/A | **82.0%** | N/A | 200k | エージェント型コーディング最強 |
| **Kimi K2 Thinking** | Open | Moonshot | N/A | N/A | 99.1% | 256k | オープンソース推論モデルの雄 |
| **Grok 4** | API | xAI | 87.5% | 75.0% | N/A | 256k | リアルタイム情報への強み |
| **Llama 4 Scout** | Open | Meta | N/A | N/A | N/A | 10M | 超高速推論 (2600 t/s) |

### 2.5 LLMの全体俯瞰表

以下の表は、歴史的モデルから最新モデルまでを含む、主要テキスト生成モデルの包括的な一覧である。

| モデル | 開発者 | 提供形態 | 主な特徴 | 商用利用 |
|--------|--------|---------|---------|---------|
| **GPT-4** (2023) | OpenAI | API & ChatGPT（クローズド） | マルチモーダル対応。人間レベルの試験スコアを達成 [^13]。 | 可 – APIの利用規約に基づく [^14] |
| **GPT-5/5.2** (2025–2026) | OpenAI | API & ChatGPT（クローズド） | GPQA Diamond 92.4%、AIME 100% [^2] [^3]。400kコンテキスト。 | 可 – APIの利用規約に基づく [^14] |
| **PaLM 2** (2023) | Google | API（Vertex AI、クローズド） | Bardを駆動。多言語、論理・コーディング能力向上 [^17]。 | 可 – Google Cloud API経由 |
| **Gemini 2.0** (2024) | Google DeepMind | API（Vertex AI） | エージェント時代向け。マルチモーダル、ツール使用 [^12]。 | 可 – 企業向け提供 [^12] |
| **Gemini 3 Pro** (2026) | Google DeepMind | API（Vertex AI） | 10Mコンテキスト。HLE 45.8%で首位 [^3]。 | 可 – Google Cloud API経由 |
| **Claude 2** (2023) | Anthropic | API & Webベータ（クローズド） | 100kコンテキスト。安全なアラインメント [^18]。 | 可 – ビジネスAPI経由 [^18] |
| **Claude Sonnet 4.5** (2026) | Anthropic | API（クローズド） | SWE-bench 82.0% [^2]。Constitutional AI。200kコンテキスト。 | 可 – ビジネスAPI経由 [^19] |
| **Grok 4** (2026) | xAI | API（クローズド） | リアルタイム情報。GPQA 87.5% [^2]。256kコンテキスト。 | 可 – API経由 |
| **Llama 2** (2023) | Meta AI | オープンウェイト | 7B〜70B。汎用チャット・コーディング [^22]。 | 可 – Metaライセンス [^22] |
| **Llama 4 Scout** (2026) | Meta AI | オープンウェイト | 2600 t/s。10Mコンテキスト [^2]。デファクトスタンダード。 | 可 – Metaライセンス |
| **Kimi K2 Thinking** (2026) | Moonshot AI | オープンウェイト | HLE 44.9%（世界2位）。AIME 99.1% [^3]。 | 可 – オープンライセンス |
| **DeepSeek-R1** (2025–2026) | DeepSeek | オープンウェイト/API | 100万トークンあたり$0.55 [^2]。コスト破壊。 | 可 |
| **Mistral** (2023–2026) | Mistral AI | オープンウェイト/API | 軽量MoE。エッジ対応。欧州市場。 | 可 – Apache 2.0等 |
| **BLOOM** (2022) | BigScience/HF | オープンウェイト（176B） | 大規模多言語。国際共同研究 [^23]。 | 可 – RAILライセンス [^23] |
| **Falcon 40B** (2023) | TII UAE | オープンウェイト（Apache-2.0） | 推論効率最適化。完全無料商用利用 [^24]。 | 可 – Apache 2.0 [^24] |
| **Cohere Command A** (2024) | Cohere | API / プライベートデプロイ | 企業向け。256kコンテキスト。RAG対応 [^20]。 | 可 – 有料API経由 [^20] |
| **Jurassic-2** (2023) | AI21 Labs | API（AI21 Studio, Bedrock） | 英語中心。タスク特化API。カスタマイズ重視 [^21]。 | 可 – API経由 [^21] |
| **Sarashina/LTM** (2025–2026) | SoftBank | API / オンプレミス | 日本語特化。通信業界向け。データ主権 [^5]。 | 可 – SoftBankサービス経由 |
| **tsuzumi 2** (2025) | NTT | API / オンプレミス | 単一GPU動作。省電力。日本語特化 [^6]。 | 可 – NTTサービス経由 |
| **cotomi** (2024–2026) | NEC | API / オンプレミス | 10倍高速推論 [^26]。MCP対応 [^27]。エージェント機能。 | 可 – NECサービス経由 |
| **Rakuten AI 3.0** (2025–2026) | Rakuten | API / オープンウェイト予定 | 700B MoE。日本語MT-Bench 8.88 [^28]。コスト90%削減。 | 可（2026春ウェイト公開予定）[^28] |
| **Takane** (2025–2026) | Fujitsu / Cohere | API / オンプレミス | 行政DX。パブコメ自動分類 [^29]。FugakuNEXT連携。 | 可 – Fujitsuサービス経由 |
| **EvoLLM-JP** (2024–2026) | Sakana AI | オープンウェイト | 進化計算による自動融合 [^30]。低コスト開発。 | 可 – オープンライセンス |

---

## 3. 画像生成モデル：制御性とワークフロー統合の深化

テキストから画像への（text-to-image）生成技術は、2022年のStable Diffusion公開を契機に急速に発展した。2026年現在、単なる画質の向上競争は一段落し、いかに意図通りに画像を制御できるか、そして業務フローに組み込めるかが焦点となっている [^11]。クローズドモデル（WebサービスやAPIで提供）とフルオープンモデル（ローカル実行可能）の両方が存在し、スタイル、品質、出力のライセンスが異なる。

### 3.1 クローズド / API提供型モデル

#### 3.1.1 OpenAI: DALL·Eシリーズ

**DALL·E 3（2023年）** は、テキストから画像生成を主流にしたDALL·Eシリーズの最新版である。GPT-4との統合により複雑なプロンプトの理解に優れ、高詳細で一貫性のある画像を生成する [^32]。ChatGPTインターフェースおよびBing Image Creator経由で利用可能であり、透明性のためデフォルトで目立たないウォーターマークを出力に含む [^32]。OpenAIはユーザーにDALL·E画像の**転載、販売、商品化**を許可しており（コンテンツポリシーに従う限り）、商用利用が可能である [^32]。

#### 3.1.2 Midjourney（v7世代）

Midjourneyは**高い美的品質**とクリエイティブでスタイリッシュな画像で知られる著名な画像生成モデルであり、依然として「芸術性」と「美的センス」において最高峰に位置する。Discord/Web UIのみでの提供に留まり、APIを公式に提供しない方針を貫いている。これは開発者にとっては制約だが、プロシューマー向けのクリエイティブツールとしての地位を確固たるものにしている。**有料サブスクライバーは生成した画像を所有**し商用利用が可能である（無料トライアルユーザーは非商用のCreative Commonsの使用権のみ）[^33]。

#### 3.1.3 Adobe Firefly

Adobeは、自社ツール（Photoshop、Premiere Pro、Illustrator）への完全統合と「権利的な安全性」を最大の武器にしている [^34]。

- **学習データの安全性**: ライセンス取得済みのAdobe Stock画像のみで学習されているため、著作権侵害のリスクが最も低い。企業コンプライアンス上の安全性を保証しており、エンタープライズプランには**補償（indemnification）**が付帯する [^34]。
- **Firefly Services API**: エンタープライズ向けにAPIを開放し、数千枚のバナーや素材を自動生成するワークフローを支援している [^35]。
- **ツール統合**: Photoshopの「Generative Fill」、Illustratorのベクターリカラーなど、既存のクリエイティブワークフローにシームレスに組み込まれている。AI生成を示すコンテンツ資格情報（ウォーターマーク）付き [^34]。
- **商用利用**: ビジネス利用に**商用的に安全**。Adobeは出力の商用利用を明示的に保証している [^34]。

#### 3.1.4 Google: Imagen 3

**Imagen 3（2024年〜）** は、Googleの最高品質テキストから画像モデルである [^36]。Vertex AI上で一般提供中であり、驚異的なディテールと最小限のアーティファクトでリアルかつ高解像度の画像を生成する [^36]。マスクベースの編集・修正およびアップスケーリングを含むビルトイン編集機能をサポートし、ブランドスタイルに合わせたカスタマイズが可能である [^36]。自動デジタルウォーターマークおよび安全フィルターを含み、Google Cloudの顧客に商用利用向けの出力を提供している [^36]。なお、Googleの初期研究モデルであるPartiやImagen（研究版）は、フォトリアリスティックな結果を実験室環境で達成し新しい拡散・Transformerアプローチを導入したが、一般公開はされなかった。

### 3.2 オープンウェイトモデル

#### 3.2.1 Stable DiffusionからFLUX.2へ

**Stable Diffusion（2022〜2023年、Stability AI + コミュニティ）** は、モデルウェイトを公開することで画像生成を民主化した歴史的なモデルである。無数のスタイルで画像を生成するオープンソース拡散モデルであり、ユーザーによるファインチューニング（アート、リアルな写真など）が可能で、**CreativeML Open RAILライセンス**に基づき商用利用が許可されている（年間売上100万ドル未満のユーザーにはCommunityライセンスの無料使用が許可、100万ドル超の場合はエンタープライズライセンスが推奨される）[^37]。

**FLUX.2（2026年、Black Forest Labs）** は、2026年現在のオープンウェイト画像モデルの決定版であり、Stable Diffusionの地位を完全に奪取した [^11]。コミュニティによるファインチューニングのベースモデルとなっている。

- **バリエーション**: 最高画質の[pro]、開発者向けの[dev]に加え、リアルタイム生成（サブ秒単位）が可能な[schnell] / [klein]を提供し、用途に応じた使い分けが可能である [^11]。

#### 3.2.2 DeepFloyd IF（2023年、Stability AI）

二段階拡散（テキストから低解像度、さらに超解像度）を使用する高品質テキストから画像モデル。DALL·Eに近い忠実度を目指し、より多くの計算を必要とするが、鮮明な結果を出しテキスト処理（画像内のテキスト描画）に優れる。**Open RAIL-Mライセンス**に基づきリリースされ、標準的な制限付きで商用利用が許可されている。

### 3.3 日本の画像生成：CyberAgentの広告クリエイティブ自動化

CyberAgentは、汎用モデルを利用するだけでなく、広告効果（CTRなど）を最大化するために特化した独自の画像生成・評価システムを構築している [^38]。

- **極予測AI**シリーズ: 生成した広告クリエイティブがどれくらいの効果を上げるかを、配信前に予測するAI。この予測スコアに基づいて、効果の高いクリエイティブのみを自動的に選別・配信するシステムを運用している [^38]。
- **独自データセット**: 広告テキスト評価用の「AdTEC」や、メイクアップ転写用の「FFHQ-Makeup」などのデータセットをHugging Faceで公開し、研究開発エコシステムに貢献している [^39]。

### 3.4 画像生成モデルの全体俯瞰表

| モデル | 開発者 | 提供形態 | 主な特徴 | 商用利用 |
|--------|--------|---------|---------|---------|
| **DALL·E 3** (2023) | OpenAI | API & ChatGPT（クローズド） | GPT-4統合。高詳細。ウォーターマーク付き [^32]。 | 可 – 転載・販売・商品化を許可 [^32] |
| **Midjourney** (v5–v7) | Midjourney Inc. | Discord/Web UI（クローズド） | 最高峰の美的品質。API未提供。 | 可 – 有料サブスクライバー [^33] |
| **Adobe Firefly** (2023) | Adobe | Web & Creative Cloud統合 | ライセンス済みデータ。IP安全。補償付き [^34]。 | 可 – 商用的に安全を保証 [^34] |
| **Imagen 3** (2024) | Google DeepMind | Vertex AI API（クローズド） | 高解像度。編集機能。安全フィルター [^36]。 | 可 – Google Cloud経由 [^36] |
| **FLUX.2** (2026) | Black Forest Labs | オープンウェイト | SD後継。pro/dev/schnell/klein [^11]。リアルタイム生成。 | 可 – オープンライセンス |
| **Stable Diffusion** (2022–23) | Stability AI | オープンウェイト | 画像生成の民主化。ファインチューニング基盤。 | 可 – Open RAILライセンス [^37] |
| **DeepFloyd IF** (2023) | Stability AI | オープンウェイト（研究） | 二段階拡散。テキスト描画に優位。 | 可 – Open RAIL-M |
| **極予測AI** (2024–2026) | CyberAgent | プラットフォーム内利用 | 広告効果予測と自動選別 [^38]。日本市場特化。 | CyberAgentサービス内 |

---

## 4. 動画生成モデル：物理シミュレーションとナラティブの時代

2026年、動画生成AIは最も劇的な進化を遂げた分野である [^10]。2024年時点の「数秒の動く画像」から、物理法則、キャラクターの一貫性、そして物語性を持った「映像作品」の生成へと質的な転換を果たした。生成動画は長さと忠実度の両面で急速に進歩しており、安全性と品質の向上に伴い、広範な商用展開が進んでいる [^40]。

### 4.1 プロプライエタリ（API/クローズド型）モデル

#### 4.1.1 OpenAI: Soraシリーズ

**Sora（Gen-1: 2024年、Gen-2: 2025年）** は、OpenAIのテキストから動画モデルとして登場した [^41]。プロンプトから短い動画クリップ（最大約1分）を生成し、既存動画の延長（クリップの続き）も可能である [^41]。共有用のソーシャルメディア風アプリと統合され、出力に可視ウォーターマークが埋め込まれる [^41]。当初は一部のChatGPT Plusユーザー（米国/カナダ）のみが非商用利用で利用可能であり [^41]、公開APIは未提供であった。

**Sora 2（2026年最新版）** は、業界のベンチマークとなる存在へと進化した [^7]。

- **物理シミュレーション**: オブジェクト間の衝突、重力、流体などの物理挙動を正確にシミュレーションし、現実世界と見紛うリアリティを実現している [^7]。
- **同期音声生成**: 映像の内容に完全に同期した効果音や環境音、会話を生成する機能が標準搭載された [^7]。
- **操作性（Steerability）**: プロンプトに対する忠実度が高く、カメラワークやキャラクターの演技指導など、監督的な指示が可能になっている [^7]。

#### 4.1.2 Google: Veoシリーズ

**Google Veo（2024年）** は、テキストまたは画像プロンプトからHD動画を生成するGoogleの動画モデルとして登場した [^36]。長いクリップでの視覚的一貫性とリアルな動きの維持に優れ、様々な映画的スタイルをサポートする [^36]。マーケティングおよびメディアコンテンツ制作を目的とし、Vertex AI上でプライベートプレビューとして提供が始まった [^36]。Imagen 3同様のセーフティ機能（ウォーターマーク、コンテンツフィルター）を搭載している [^36]。

**Veo 3.1（2026年最新版）** は、YouTube Shortsなどへの統合を見据えた実用性を重視している [^8]。

- **ネイティブ4K**: 4K解像度の動画生成をネイティブでサポートし、プロフェッショナルな映像制作ワークフローに耐えうる画質を提供する [^8]。
- **編集機能**: 特定の開始フレームと終了フレームを指定してその間を生成する機能や、参考画像を用いてスタイルやキャラクターを指定する機能など、クリエイター向けの制御機能が充実している [^8]。

#### 4.1.3 Runway Gen-2（2023年〜）

Runway MLが開発するマルチモーダル動画生成モデル。テキストまたは画像+テキストプロンプトから4〜8秒の動画を作成する。比較的安定した一貫性のある結果で知られ、実写、アクション、アニメーションなど様々なスタイルに対応する。クリエイティブプロフェッショナルにAI生成動画の**完全な権利**を付与しており [^42]、ミュージックビデオや広告でRunway Gen-2のクリップがすでに使用されている。Free、Standard、Proのすべてのプランに商業的権利が含まれ、商用利用が可能である [^42]。

#### 4.1.4 Pika Labs（Pika 2.2、2024年〜）

人気のテキストから動画ジェネレーター。Web/Discordボット経由で利用可能。最大約10秒のHD（720p/1080p）動画を生成し [^43]、短いクリップの高速生成（ほぼリアルタイム）に注力している [^40]。開始/終了フレーム指定などの制御機能を提供し、ストーリーテリングの質を向上させている。ソーシャルメディアコンテンツに広く利用されており、商用利用が許可されている [^40]。

#### 4.1.5 Luma AI – Ray 2（2024年〜）

映画的なリアリズムを重視した高品質テキストから動画モデル [^44]。5〜10秒の動画を約10秒で生成する [^44]。複数の被写体やカメラの動きを含む複雑なシーンを処理し、テキストおよび/または画像入力を受け付け、キャラクターやモーションの一貫性を維持する [^44]。LumaのプラットフォームおよびAWS Bedrock経由で開発者にも提供されており [^44]、商用利用向けにライセンスされている。

#### 4.1.6 Kuaishou: Klingシリーズ

中国Kuaishou（快手）の**Kling**は、生成時間の長さと人物動作の自然さで支持されている [^45] [^46]。

- **Kling 2.0（2025年）**: 激しい動きのシーン（スポーツ、ダンス、アクション）に特化し、優れた物理演算と動的一貫性で知られる [^45]。速い動きを多くの競合より上手に処理する [^46]。
- **Kling 2.6 / 3.0（2026年）**: 最長2〜3分の動画生成が可能であり、ショートドラマなどの制作に適している。寛大な無料枠を提供しており、一般ユーザーによるソーシャルメディアコンテンツの生成に広く利用されている。
- **商用利用**: Kuaishouのプラットフォームおよびパートナー向けに商用提供されている [^40]。

#### 4.1.7 MiniMax Hailuo（2025年〜）

中国のスタートアップMiniMaxが開発したテキストから動画モデル。多言語プロンプトをサポートし、多言語理解を重視した短い動画を生成する。リアル系とCGの両方の幅広いスタイルを目指しており、商用利用が許可されている [^40]。

#### 4.1.8 Amazon Nova Reel（2024年〜）

AWS上のテキスト・画像から動画モデル [^47]。最大**2分**の動画を生成可能（6秒セグメントを結合、720p/24fps）であり、**マルチショットストーリーボーディング**が可能である（ユーザーが各セグメントにシーンプロンプトを提供）[^47]。AWSワークフローとの統合によるプロフェッショナルなコンテンツ制作向けに設計されており、AI生成フレームを検出するコンテンツプロベナンスツールを搭載している [^47]。AWSの商用顧客向けに提供され、プロベナンスウォーターマークおよびBedrock利用規約によるIP補償が付帯する。

### 4.2 オープンソース動画モデルの革命

2026年は「動画生成のオープンソース元年」とも呼ぶべき年となった [^10]。

#### 4.2.1 Alibaba Cloud: Wan 2.6

Alibabaの**Wan 2.6**は、オープンソースでありながらSoraやVeoに匹敵する機能を持ち、市場に破壊的な影響を与えている [^9]。

- **Starring（キャスティング機能）**: 任意の参考画像や動画からキャラクターを抽出し、新しいシーンに一貫性を保ったまま登場させる機能を搭載している [^9]。これにより、AI動画の最大の課題であった「シーンごとの顔崩れ」が解消された。
- **マルチショット・ストーリーテリング**: 複数のカットを連続して生成し、15秒の物語性のある動画を作成できる [^9]。
- **軽量動作**: 14Bパラメータのモデルでありながら、コンシューマー向けGPU（RTX 4090等）で動作するよう最適化されている [^9]。

#### 4.2.2 Lightricks: LTX-2

**LTX-2**は、オープンソースとして初めてネイティブ**4K**生成に対応したモデルである [^10]。

- **クリーンなライセンス**: Getty ImagesやShutterstockのライセンス済みデータのみで学習されており、商用利用における著作権リスクをクリアにしている点が企業ユーザーに評価されている [^10]。

### 4.3 動画生成モデルの全体俯瞰表

| モデル | 提供元 | 提供形態 | 主な特徴 | 商用利用 |
|--------|--------|---------|---------|---------|
| **Sora 2** (2026) | OpenAI | ChatGPTプラグイン/API | 物理シミュレーション。同期音声。監督的操作 [^7]。 | 段階的に商用提供中 |
| **Sora** (Gen-1/2, 2024–25) | OpenAI | ChatGPTプラグイン（クローズドベータ） | 最大1分クリップ。ウォーターマーク付き [^41]。 | 限定的 – 非商用利用 [^41] |
| **Veo 3.1** (2026) | Google | Vertex AI API | ネイティブ4K。編集機能充実 [^8]。 | 可 – 企業向け提供 |
| **Veo** (2024) | Google DeepMind | Vertex AI（プレビュー） | HD動画生成。映画的スタイル。安全機能 [^36]。 | 限定的 – プレビュー [^36] |
| **Runway Gen-2** (2023) | Runway ML | Webアプリ & API | 4〜8秒動画。多スタイル対応。完全な権利付与 [^42]。 | 可 – 全プランで商用利用可 [^42] |
| **Pika 2.2** (2024) | Pika Labs | Webプラットフォーム | 最大10秒HD [^43]。高速生成。フレーム制御。 | 可 [^40] |
| **Luma Ray 2** (2024) | Luma Labs | Webアプリ & AWS Bedrock API | 映画的リアリズム。10秒で生成 [^44]。 | 可 – 商用ライセンス |
| **Kling 2.6/3.0** (2025–26) | Kuaishou | アプリ & API | 最長2〜3分。物理演算 [^45] [^46]。寛大な無料枠。 | 可 – プラットフォーム経由 [^40] |
| **Hailuo** (2025) | MiniMax | API（ベータ） | 多言語プロンプト。多スタイル。 | 可 [^40] |
| **Nova Reel** (2024) | Amazon AWS | Amazon Bedrock API | 最大2分。ストーリーボード [^47]。IP補償。 | 可 – AWS商用顧客向け |
| **Wan 2.6** (2026) | Alibaba Cloud | オープンソース | Starring機能。マルチショット [^9]。コンシューマーGPU対応。 | 可 – オープンライセンス |
| **LTX-2** (2026) | Lightricks | オープンソース | 初のOSSネイティブ4K。ライセンス済みデータ [^10]。 | 可 – クリーンライセンス |

---

## 5. 音声・音楽生成モデル：商用レベルへの到達

音声・音楽生成AIは、テキスト音声合成（TTS）、ボイスクローニング/変換、音楽生成を含む広範な領域をカバーしている。2025年のブレイクスルーを経て、2026年にはプロフェッショナルユースに耐える品質に到達した [^48]。

### 5.1 テキスト音声合成（TTS）・ボイスAI

リアルな音声をクラウドサービスとして提供するものもあれば、ローカルでの音声生成を可能にするオープンソースプロジェクトもある。

#### 5.1.1 ElevenLabs Speech（2023年〜）

ElevenLabsは商用AI音声合成の最前線を体現するスタートアップである。高度にリアルなTTSおよびボイスクローニングサービスを提供し、複数の音声/アクセントに対応する。短いサンプルから話者の声を模倣可能であり、オーディオブックのナレーション、動画のボイスオーバーなどに広く利用されている。APIにより開発者は高品質な音声を統合できるが、悪用防止のためスタジオの使用を制限している。商用利用にはEnterpriseプランが必要であり、Standardプランは個人利用のみに限定される [^49]。

#### 5.1.2 Coqui XTTS v2（2023年、オープンソース）

**多言語**ゼロショットTTSモデル（17言語対応）[^50]。6秒のサンプルからボイスクローニングが可能で [^50]、感情や話し方のスタイルを言語間で転写する。CoquiのTTS API/Studioを駆動している。モデルはオープンであり、Coquiの公開モデルライセンスに基づき、規定条件下での商用利用が許可されている。

#### 5.1.3 Bark（2023年、Suno / オープンソース）

高度にリアルな音声（さらには音楽/ノイズも）を生成する生成テキスト音声モデル [^51]。多言語・多スタイルに標準対応し、明示的な学習なしでのゼロショットボイスクローニングが可能である。**MITライセンス**で公開されており、商用プロジェクトに完全にオープンで利用可能である [^51] [^52]。

#### 5.1.4 Microsoft VALL-E（2023年、研究プロトタイプ）

**ゼロショットボイスクローニング**モデルとして、ターゲット音声のわずか**3秒**のサンプルからパーソナライズされた音声を生成することに成功した [^53]。話者の音色、感情、音響環境を保持する能力を実証した [^53]。倫理的懸念（ボイススプーフィングのリスク）から一般公開されていないが、多くの後続ツールに影響を与えた研究上のブレークスルーである。商用利用は不可（研究専用）。

#### 5.1.5 Meta Voicebox（2023年、研究プロトタイプ）

汎用的な生成音声モデルとして、**6言語**で音声を合成でき、ノイズ除去、音声コンテンツの補完/編集、言語間のボイススタイル転送が可能である [^54]。高品質な多言語TTSおよび音声編集能力を実証したが、Metaは悪用リスクを理由にリリースを見送った [^55]。一般公開されておらず、商用利用は不可。

#### 5.1.6 クラウドTTSサービス

**Amazon Polly（2016年〜）**: 数十言語の自然な音声によるクラウドTTSサービス。ボイスオーバー、IVR（自動音声応答）などに広く利用されており、AWS利用規約に基づき出力を商用利用可能である。

**Azure Neural TTS（2019年〜）**: Microsoft Azure Cognitive Services内の高度なニューラルTTS。カスタマイズ可能な音声フォントと**Custom Neural Voice**（話者の同意が必要）によるクローニングを提供する。約400種の音声、複数言語に対応し、アクセシビリティやチャットボットに利用されている。Azure経由での商用アプリに許可されている。

### 5.2 音楽生成

音楽生成AIは、2025年のブレイクスルーを経て、2026年には「ラジオ放送レベル」の楽曲を生成可能な段階に達した [^48]。

#### 5.2.1 コンシューマー向けプラットフォーム

**Suno**: 市場を牽引する2大サービスの一つ。ポップスやロックなどの歌モノに強みを持ち、歌詞を入力するだけで完成度の高い楽曲を生成する [^48]。直感的なインターフェースで一般ユーザーにも広く普及している。

**Udio**: もう一つの主要サービス。電子音楽や複雑な構成、高音質に強みを持つ [^48]。プロフェッショナルな音楽制作にも耐えうる品質を提供している。

#### 5.2.2 オープンソースの衝撃：HeartMuLa

2026年の大きなトピックは、**HeartMuLa**の登場である [^56]。

- **商用レベルのオープンソース**: SunoやUdioに匹敵する品質を持ちながら、完全なオープンソースとして公開された [^56]。
- **技術仕様**: 独自の音声コーデック「HeartCodec」と階層型LLMを組み合わせ、歌詞、ジャンルタグ、参考音声を条件として、最大6分間の楽曲を生成できる [^56]。これにより、開発者は自前の音楽生成アプリやサービスを構築することが可能になった。

### 5.3 音声・音楽生成モデルの全体俯瞰表

| モデル | 提供元 | 提供形態 | 主な特徴 | 商用利用 |
|--------|--------|---------|---------|---------|
| **ElevenLabs Speech** (2023〜) | ElevenLabs | API & Web Studio（クローズド） | リアルTTS。ボイスクローニング。多言語。 | 可 – Enterpriseプラン [^49] |
| **XTTS v2** (2023) | Coqui | オープンウェイト | 17言語。6秒クローニング [^50]。スタイル転写。 | 可 – 公開モデルライセンス |
| **Bark** (2023) | Suno | オープンウェイト（MIT） | リアル音声+音楽/ノイズ。ゼロショットクローニング [^51]。 | 可 – MITライセンス [^52] |
| **VALL-E** (2023) | Microsoft Research | 研究プロトタイプ（非公開） | 3秒サンプルでクローニング。音色・感情保持 [^53]。 | 不可 – 研究専用 |
| **Voicebox** (2023) | Meta AI | 研究プロトタイプ（非公開） | 6言語合成。ノイズ除去。音声編集 [^54]。 | 不可 – 非公開 [^55] |
| **Amazon Polly** (2016+) | Amazon AWS | API（クラウドサービス） | 数十言語。ニューラルTTS。IVR/ボイスオーバー。 | 可 – AWS利用規約 |
| **Azure Neural TTS** (2019+) | Microsoft Azure | API（クラウドサービス） | 400種音声。カスタム音声フォント。 | 可 – Azure経由 |
| **Suno** (2024–2026) | Suno | Webプラットフォーム（クローズド） | ポップス・ロック系歌モノ [^48]。直感的UI。 | 可 – サブスクリプション |
| **Udio** (2024–2026) | Udio | Webプラットフォーム（クローズド） | 電子音楽。複雑な構成。高音質 [^48]。 | 可 – サブスクリプション |
| **HeartMuLa** (2026) | HeartMuLa | オープンソース | 商用レベル品質。HeartCodec。最大6分。階層型LLM [^56]。 | 可 – オープンライセンス |

---

## 6. インフラストラクチャと倫理・規制

### 6.1 計算資源と「AI主権」

生成AIモデルの学習と推論には膨大な計算資源（特にGPU）が必要であり、その確保は国家的な課題となっている [^25]。

- **日本のGENIACプロジェクト**: 経済産業省とNEDOが主導し、計算資源の提供、データセットの構築支援、ビジネスマッチングを行うことで、国内の基盤モデル開発能力を底上げしている [^4]。
- **地方データセンター**: Ubitusによる舞鶴市でのAIデータセンター建設など、電力供給とセキュリティを考慮した地方分散型のインフラ整備が進んでいる [^57]。
- **ハードウェア国産化**: FujitsuのArmベースCPU「MONAKA-X」や理化学研究所の「FugakuNEXT」など、計算インフラそのものの国産化も推進されている。

### 6.2 エージェントワークフローの標準化

LLMが単なるチャットボットから、ツールを使って仕事をする「エージェント」へと進化する中で、接続プロトコルの標準化が進んでいる。

- **MCP (Model Context Protocol)**: AnthropicやNECが採用するこのプロトコルにより [^27]、AIモデルが社内のデータベース、Slack、ファイルサーバーなどに安全に接続し、情報を取得・操作するための標準規格が確立されつつある。
- **Google Gemini 2.0のエージェント設計**: Googleもまた「エージェント時代」を標榜し、自律的タスクエージェント向けにモデルを設計している [^12]。

### 6.3 規制環境

各国の規制アプローチは大きく異なっている。

- **EU**: EU AI Actによる厳格な包括規制を実施。ハイリスクAIシステムに対する義務や、汎用AIモデルの透明性要件を定めている。
- **日本**: 欧州のような厳格な包括規制ではなく、イノベーションを阻害しない「ソフトロー（ガイドラインベース）」のアプローチをとっている [^25]。著作権法においても、AI学習のためのデータ利用に対して比較的寛容な解釈がなされており、これが「機械学習パラダイス」として海外企業の日本拠点設立や投資を呼び込む要因となっている [^25]。
- **責任あるAI**: Google、Adobe、Amazonなど主要プレイヤーは、ウォーターマーク、コンテンツフィルター、プロベナンス（来歴追跡）ツールなどの安全機能をモデルに組み込むことで [^36] [^47] [^34]、規制環境の変化に先手を打っている。

### 6.4 ライセンスと商用利用の整理

生成AIモデルの商用利用に関するライセンス体系は多様である。主な類型を以下に整理する。

- **プロプライエタリAPI**: OpenAI、Google、Anthropicなどは、API利用規約に基づき出力の商用利用を許可している。出力はユーザーに帰属するケースが多い [^14] [^19]。
- **オープン（Apache 2.0 / MIT）**: Falcon [^24]、Bark [^52] などは、完全に自由な商用利用が可能である。
- **Open RAIL系**: Stable Diffusion [^37]、BLOOM [^23]、DeepFloyd IFなどは、倫理的使用制限付きで商用利用を許可している（違法・有害な利用は禁止）。
- **条件付きオープン**: Meta Llamaシリーズは、非常に大規模な配布者（月間アクティブユーザー7億人超）を除き商用利用を許可している [^22]。
- **研究専用（CC BY-NC等）**: 一部のオープンウェイトモデル（Cohereの研究版など）は非商用利用に限定されている [^20]。
- **サブスクリプション型**: Midjourneyは有料サブスクライバーに商用利用権を付与し、無料ユーザーにはCreative Commonsの非商用利用権のみを付与している [^33]。

---

## 7. 結論

2026年2月時点の生成AI市場は、技術的な「魔法」の段階を終え、産業的な「インフラ」としての地位を確立した。テキスト、画像、動画、音声・音楽のあらゆるモダリティにおいて、API提供型のクローズドモデルとオープンウェイトモデルの双方が商用レベルの品質に到達し、企業は自社の要件に応じて最適な選択肢を持つに至っている。

グローバルレベルでは、**OpenAI（GPT-5.2、Sora 2、DALL·E 3）** と **Google（Gemini 3 Pro、Veo 3.1、Imagen 3）** が最高峰の性能を競う一方、**Anthropic（Claude 4）** がエージェント型AIとしての信頼性で差別化を図っている。オープンソースコミュニティは **Llama 4**、**Wan 2.6**、**FLUX.2**、**HeartMuLa** によってクローズドモデルの独占を崩し、技術の民主化を強力に推進している。中国勢（**Moonshot AI**、**DeepSeek**、**Kuaishou**、**Alibaba**）もまた、推論能力やコスト効率で世界レベルの競争力を示している。

音声合成の領域では、**ElevenLabs**が商用TTSのリーダーとして確立する一方、**Bark**や**XTTS**などのオープンソースモデルが多言語音声生成を民主化した。音楽生成では**Suno**と**Udio**が市場を牽引し、**HeartMuLa**の登場によりオープンソースでも商用レベルの楽曲生成が可能となった。

日本国内においては、**SoftBank**、**NTT**、**NEC**、**Rakuten**、**Fujitsu**、**Sakana AI** といった主要プレイヤーが、それぞれの強み（通信、省電力、速度、Eコマース、行政、進化計算）を活かした「ソブリンAI」を構築し、外資依存からの脱却と独自の価値創出に成功している。特に、日本語特化能力とデータ主権を担保したこれら国産モデルは、セキュリティ要件の厳しい行政、医療、金融分野において、グローバルモデルに対する強力な代替手段となっている。

今後は、単一モデルの性能競争から、複数のモデルやツールを組み合わせた「エージェントワークフロー」の構築、そしてそれを支える「自律的なインフラ」の整備が、企業の競争力を決定づける主要因となるだろう。同時に、オープンウェイトモデルの成熟により、企業はAPI依存から脱却し、自社インフラ上での高度なAI運用という選択肢を現実的に手にしている。この「選択肢の多様化」こそが、2026年の生成AI市場を規定する最も重要な特徴である。

---

## 脚注・参照

[^1]: Stanford AI Experts Predict What Will Happen in 2026 — https://hai.stanford.edu/news/stanford-ai-experts-predict-what-will-happen-in-2026
[^2]: LLM Leaderboard 2025 - Vellum AI — https://www.vellum.ai/llm-leaderboard
[^3]: AI Model Benchmarks Feb 2026 | lmcouncil — https://lmcouncil.ai/benchmarks
[^4]: GENIAC / Ministry of Economy, Trade and Industry — https://www.meti.go.jp/english/policy/mono_info_service/geniac/index.html
[^5]: SoftBank Corp.'s Large Telecom Model — https://www.softbank.jp/en/corp/technology/research/topics/173/
[^6]: NTT's Large Language Models 'tsuzumi 2' — https://www.rd.ntt/e/research/LLM_tsuzumi.html
[^7]: Sora 2 System Card | OpenAI — https://openai.com/index/sora-2-system-card/
[^8]: Generate videos with Veo 3.1 | Google AI — https://ai.google.dev/gemini-api/docs/video
[^9]: Wan AI: Leading AI Video Generation Model — https://wan.video/
[^10]: Best Video Generation AI Models in 2026 - Pinggy — https://pinggy.io/blog/best_video_generation_ai_models/
[^11]: The Best Open-Source Image Generation Models in 2026 - BentoML — https://www.bentoml.com/blog/a-guide-to-open-source-image-generation-models
[^12]: Google introduces Gemini 2.0: A new AI model for the agentic era — https://blog.google/innovation-and-ai/models-and-research/google-deepmind/google-gemini-ai-update-december-2024/
[^13]: GPT-4 released: new OpenAI 'multi-modal' model can read images — https://www.techmonitor.ai/digital-economy/ai-and-automation/gpt-4-openai-multimodal-chatgpt
[^14]: Copyright in the Generative AI Era - LinkedIn — https://www.linkedin.com/pulse/copyright-generative-ai-era-amita-kapoor-wjkbc
[^15]: OpenAI's long-awaited GPT-5 model nears release | Reuters — https://www.reuters.com/business/retail-consumer/openais-long-awaited-gpt-5-model-nears-release-2025-08-06/
[^16]: GPT-5 - Wikipedia — https://en.wikipedia.org/wiki/GPT-5
[^17]: Google launches a PaLM API and injects AI chatbot tech into Workspace — https://www.emarketer.com/content/google-launches-palm-api-injects-ai-chatbot-tech-workspace
[^18]: Claude 2 | Anthropic — https://www.anthropic.com/news/claude-2
[^19]: Do You Own the Lyrics You Create with Claude? - CometAPI — https://www.cometapi.com/do-you-own-the-lyrics-you-create-with-claude/
[^20]: Cohere targets global enterprises with new highly multilingual Command A model requiring only 2 GPUs | VentureBeat — https://venturebeat.ai/cohere-targets-global-enterprises-with-new-highly-multilingual-command-a-model-requiring-only-2-gpus
[^21]: OpenAI Rival AI21 Launches Jurassic-2 Customizable Language Model — https://aibusiness.com/nlp/openai-rival-ai21-launches-jurassic-2-customizable-language-model-
[^22]: What Is Llama 2? | IBM — https://www.ibm.com/think/topics/llama-2
[^23]: The legal aspects of licensing for commercial purposes - Xebia — https://xebia.com/blog/large-language-models-the-legal-aspects-of-licensing-for-commercial-purposes/
[^24]: Falcon, the New Open Source Commercial LLM, Explained — https://www.deeplearning.ai/the-batch/falcon-the-new-open-source-commercial-llm-explained/
[^25]: Japan's $6 Billion 'Sovereign AI' Gambit — https://investor.wedbush.com/wedbush/article/tokenring-2026-1-13-japans-6-billion-sovereign-ai-gambit-a-high-stakes-race-for-technological-autonomy
[^26]: NEC Develops High-speed Generative AI Large Language Models (LLM) — https://www.nec.com/en/press/202404/global_20240424_01.html
[^27]: NEC Upgrades "cotomi" to Advance AI Agent Adoption — https://itbusinesstoday.com/tech/nec-upgrades-cotomi-to-advance-ai-agent-adoption/
[^28]: Rakuten Unveils Japan's Largest High-Performance AI Model — https://global.rakuten.com/corp/news/press/2025/1218_01.html
[^29]: Fujitsu's Takane LLM — https://www.acnnewswire.com/press-release/english/104972/
[^30]: SakanaAI/EvoLLM-JP-A-v1-7B — https://huggingface.co/SakanaAI/EvoLLM-JP-A-v1-7B
[^31]: NTT and Sakana AI sign a collaboration agreement — https://group.ntt/en/newsrelease/2023/11/13/231113b.html
[^32]: What Is Dall-E 2 and How to Use Dall-E 2 in Marketing? - Attention Insight — https://attentioninsight.com/what-is-dall-e-2-and-how-to-use-dall-e-2/
[^33]: Using Images & Videos Commercially – Midjourney — https://docs.midjourney.com/hc/en-us/articles/27870375276557-Using-Images-Videos-Commercially
[^34]: Adobe Firefly | Comprehensive & Commercially Safe AI Content Creation for Businesses — https://business.adobe.com/products/firefly-business/firefly-ai-approach.html
[^35]: Adobe Firefly Services API — https://business.adobe.com/products/firefly-business/firefly-services.html
[^36]: Google Introduces Veo and Imagen 3 for Advanced Media Generation on Vertex AI - InfoQ — https://www.infoq.com/news/2024/12/veo-imagen-vertex-ai/
[^37]: Stability AI License — Stability AI — https://stability.ai/license
[^38]: CyberAgent Internet Advertising — https://www.cyberagent.co.jp/en/service/internetad/
[^39]: CyberAgent on Hugging Face — https://huggingface.co/cyberagent
[^40]: Top 8 AI Video Generators in 2025: Runway, Kling, Sora, Ray2, and More Compared for Creators & Businesses | Medium — https://renecoburger.medium.com/ai-video-in-2025-a-creators-guide-to-ray2-runway-gen-2-kling-sora-veo-and-nova-reel-d207b1323e2b
[^41]: Sora (text-to-video model) - Wikipedia — https://en.wikipedia.org/wiki/Sora_(text-to-video_model)
[^42]: Usage rights – Runway — https://help.runwayml.com/hc/en-us/articles/18927776141715-Usage-rights
[^43]: Pika 2.1: Professional Text-to-Video AI Generator | fal — https://fal.ai/models/fal-ai/pika/v2.1/text-to-video
[^44]: Luma AI Launches Ray 2 to Create Videos From Text and Images — https://thelettertwo.com/2024/12/04/luma-ai-introduces-ray-2-model-enabling-video-creation-from-text-and-images-in-seconds/
[^45]: Kling AI: AI Image&Video Maker - Apps on Google Play — https://play.google.com/store/apps/details?id=kling.ai.video.chat&hl=en_US
[^46]: Kling AI Video Generator: Image/Text to Video with Kling 2.1 Free — https://www.easemate.ai/kling-ai-video-generator
[^47]: Generating videos with Amazon Nova Reel - Amazon Nova — https://docs.aws.amazon.com/nova/latest/userguide/video-generation.html
[^48]: Best AI Music Generators in 2026 | WaveSpeedAI — https://wavespeed.ai/blog/posts/best-ai-music-generators-2026/
[^49]: ElevenLabs — A Complete List of Must-Know GenFM Terms — https://elevenlabs.io/studio-terms
[^50]: coqui/XTTS-v2 · Hugging Face — https://huggingface.co/coqui/XTTS-v2
[^51]: suno-ai/bark: Text-Prompted Generative Audio Model - GitHub — https://github.com/suno-ai/bark
[^52]: Suno AI Bark AI Reviews: Use Cases, Pricing & Alternatives — https://www.futurepedia.io/tool/suno-ai-bark
[^53]: VALL-E — https://www.microsoft.com/en-us/research/project/vall-e-x/
[^54]: Home | VoiceBox — https://voicebox.metademolab.com/
[^55]: Introducing Voicebox: The first generative AI model for speech to generalize across tasks — https://ai.meta.com/blog/voicebox-generative-ai-model-speech/
[^56]: HeartMuLa: A Family of Open Sourced Music Foundation Models — https://www.alphaxiv.org/overview/2601.10547
[^57]: Ubitus Partners with Maizuru City for AI Data Center — https://ubitus.net/2026-maizuru-ai-data-center-en/
