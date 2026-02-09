# テキスト・音声・画像・動画にわたる生成AIモデル（2024–2026）

生成AIは、テキスト（大規模言語モデル）、音声、画像、動画を含む複数のモダリティにおいて急速に進歩してきた。以下では、各カテゴリの主要モデルを網羅的に概説し、**APIベースのサービス**と**オープンウェイト（オープンソース）モデル**の両方を取り上げる。各モデルについて、提供元、提供形態、主な特徴、生成タイプ、**商用利用**の可否をまとめている。

---

## テキスト生成モデル（LLM）

大規模言語モデル（LLM）は、チャットボット、コンテンツ作成、コーディング支援などのテキスト生成を行う。大手テクノロジー企業はクラウドAPI経由で強力なLLMを提供し、オープンソースコミュニティはダウンロード可能なモデルを提供している。

**表：主要テキスト生成モデル（LLM）**

| モデル | 開発者 | 提供形態 | 主な特徴・用途 | タイプ | 商用利用 |
|--------|--------|---------|-------------|--------|---------|
| **GPT-4** (2023) | OpenAI | API & ChatGPTアプリ（クローズド） | 高度な汎用LLM。テキスト（および画像）を入力として受け付けるマルチモーダル対応 [^1]。強力な推論力と創造的文章力を持ち、人間レベルの試験スコアを達成 [^1]。 | テキスト | **可** – OpenAIのAPI/利用規約に基づく。出力はユーザーに帰属 [^2]。 |
| **GPT-5** (2025) | OpenAI | API & ChatGPT（クローズド） | OpenAIの最新モデル。マルチモーダル対応で、コーディング・数学能力が向上 [^3]。GPT-4からの推論能力の段階的改善。2025年8月7日に一般公開 [^4]。 | テキスト | **可** – API/ChatGPT経由（プロプライエタリサービス）[^4]。 |
| **Claude 2** (2023) | Anthropic | API & Webベータ（クローズド） | フレンドリーなアシスタントLLM。長文書向けに非常に大きなコンテキスト（10万トークン）を持つ [^5]。コーディングと推論に優れ、より安全なアラインメントを実現。 | テキスト | **可** – ビジネスAPI経由（商用利用規約あり）[^5]。（無料チャットサイトは非商用のみ。） |
| **Llama 2** (2023) | Meta AI | オープンウェイト（ダウンロード可能） | 7B〜70Bパラメータのオープンソースモデルファミリー。汎用チャットとコーディングに優れる。研究・商用利用のために無料提供 [^6]（Metaの「オープンアプローチ」LLM）。 | テキスト | **可** – Metaのライセンスに基づき許可（非常に大規模な配布者を除く）[^6]。 |
| **PaLM 2** (2023) | Google | API（Vertex AI経由、クローズド） | Google **Bard**を支える多言語LLM。論理・コーディング能力が向上 [^7]。Google Workspaceのスマート機能を駆動。 | テキスト | **可** – Google Cloud API経由（ビジネス利用可）。 |
| **Gemini 2.0** (2024) | Google DeepMind | API（Vertex AI）& 統合アプリ | 「エージェント時代」のための次世代Googleモデル [^8]。**マルチモーダル**（ネイティブ画像・音声出力）およびツール使用能力 [^8]。自律的タスクエージェント向けに設計。開発者およびGoogle製品内で公開 [^8]。 | テキスト | **可** – 信頼されたテスター・企業向けに提供（安全ガードレール付き）[^8]。 |
| **BLOOM** (2022) | BigScience/HF | オープンウェイト（176Bモデル） | 研究コラボレーションにより学習された大規模多言語LLM。多言語での研究・コンテンツ生成に有用。 | テキスト | **可** – **RAILライセンス**に基づき、使用制限付き（違法・有害利用禁止）で**商用利用を許可** [^9]。 |
| **Falcon 40B** (2023) | TII UAE | オープンウェイト（Apache-2.0） | 高ランクのオープンLLM（40Bパラメータ、7B/180Bバリアントあり）。チャットとQAの性能に優れる。推論効率に最適化。 | テキスト | **可** – Apache 2.0ライセンス（**商用アプリケーション**に無料）[^10]。 |
| **Cohere Command** (2024) | Cohere（スタートアップ） | API（クラウド & プライベートデプロイ） | **企業向け**LLMファミリー（例：Command A 111B）。ビジネスタスクに最適化：多言語対応、256kコンテキスト、検索拡張生成（RAG）、ツール使用 [^11]。企業向けに**プライベートモデルホスティング**を提供。 | テキスト | **可** – Cohereの有料API/プラットフォーム経由。（オープンウェイトは研究専用、CC BY-NCライセンス）[^11]。 |
| **Jurassic-2** (2023) | AI21 Labs | API（AI21 Studio, Bedrock） | イスラエルAI21のLLM（英語中心、多言語対応あり）。汎用テキスト生成およびタスク特化API（要約、言い換えなど）を提供 [^12]。容易なカスタマイズを重視。 | テキスト | **可** – **商用利用向けに設計**。APIおよびAWS Bedrock経由で提供 [^12]。 |

**注記：** **GPT-4/5**や**Claude 2**のようなLLMはプロプライエタリだが、APIやチャットアプリを通じて広くアクセス可能である（OpenAIとAnthropicはユーザーに出力の所有権を付与 [^2] [^13]）。一方、**Llama 2、Falcon、BLOOM**のようなオープンモデルは、自由にセルフホスト・統合でき、開発者により大きな制御権を与える（非常に大規模な利用にはライセンス上の注意事項あり [^6]）。企業向けスタートアップ（**Cohere、AI21**）は、クラウドプラットフォームとの提携によるカスタムソリューションに注力している。**Google**のモデル（PaLM→Gemini）はBardアシスタントとVertex AIサービスを駆動しており、現在はマルチモーダルおよび「エージェント」機能を重視して競争力を維持している [^8]。

---

## 音声生成モデル（TTS & ボイスAI）

生成音声モデルには、**テキスト音声合成（TTS）**、ボイスクローニング/変換システム、その他のオーディオジェネレーターが含まれる。リアルな音声をクラウドサービスとして提供するものもあれば、ローカルでの音声生成を可能にするオープンソースプロジェクトもある。

**表：主要音声生成モデル**

| モデル | 提供元 | 提供形態 | 主な特徴・用途 | タイプ | 商用利用 |
|--------|--------|---------|-------------|--------|---------|
| **ElevenLabs Speech** (2023〜) | ElevenLabs（スタートアップ） | API & Web Studio（クローズド） | 高度にリアルなTTSおよびボイス**クローニング**サービス。複数の音声/アクセントに対応。短いサンプルから話者の声を模倣可能。オーディオブックのナレーション、動画のボイスオーバーなどに広く利用。 | 音声 | **可** – 商用利用にはEnterpriseプランが必要（Standardプランは個人利用のみ）[^14]。 |
| **XTTS v2** (2023) | Coqui（オープンソース） | オープンウェイト（HFモデル） | **多言語**ゼロショットTTSモデル [^15]（17言語対応）。6秒のサンプルから**ボイスクローニング**が可能 [^15]。感情や話し方のスタイルを言語間で転写。CoquiのTTS API/Studioを駆動。 | 音声 | **可** – モデルはオープン。Coquiの公開モデルライセンスに基づきリリース（規定条件下での商用利用を許可）。 |
| **Bark** (2023) | Suno（オープンソース） | オープンウェイト（GitHub/HF） | 高度にリアルな音声（さらには音楽/ノイズも）を生成する生成**テキスト音声**モデル。多言語・多スタイルに標準対応。明示的な学習なしでのゼロショットボイスクローニング。 | 音声 | **可** – MITライセンス（商用プロジェクトに完全オープン）[^16] [^17]。 |
| **VALL-E** (2023) | Microsoft Research | 研究プロトタイプ（公開APIなし） | **ゼロショットボイスクローニング**モデル – ターゲット音声のわずか3秒のサンプルからパーソナライズされた音声を生成 [^18]。話者の音色、感情、音響環境を保持 [^18]。倫理的懸念（ボイススプーフィングのリスク）から一般公開されていない。 | 音声 | **不可** – 商用利用不可（研究専用。複数のオープン実装に影響を与えた）。 |
| **Voicebox** (2023) | Meta AI | 研究プロトタイプ（社内） | 汎用的な生成音声モデル（一般公開されていない）。**6言語で音声を合成**でき、ノイズ除去、**音声コンテンツの補完/編集**、言語間のボイススタイル転送が可能 [^19]。高品質な多言語TTSおよび音声編集能力を実証。 | 音声 | **不可** – 一般公開されていない（Metaは悪用リスクを理由にリリースを見送った [^20]）。 |
| **Amazon Polly** (2016+) | Amazon AWS | API（クラウドサービス） | 数十言語の自然な音声によるクラウドTTSサービス。現代的な「ゼロショット」という意味での生成モデルではない（音声は事前設計済み）が、ボイスオーバー、IVRなどに広く利用（ニューラルTTSの初期事例）。 | 音声 | **可** – AWS利用規約に基づき出力を商用利用可能。 |
| **Azure Neural TTS** (2019+) | Microsoft Azure | API（クラウドサービス） | Azure Cognitive Services内の高度なニューラルTTS。カスタマイズ可能な音声フォントと**Custom Neural Voice**によるクローニング（話者の同意が必要）を提供。約400種の音声、複数言語に対応。アクセシビリティやチャットボットに利用。 | 音声 | **可** – Azure経由での商用アプリに許可（コンテンツルールおよびカスタム音声の承認に従う）。 |

**注記：** **ElevenLabs**は商用AI音声合成の最前線を体現している – そのAPIにより開発者は高品質な音声を統合できるが、悪用防止のためスタジオの使用を制限している（商用プロジェクトにはエンタープライズライセンスが必要）[^14]。オープンソース側では、**Coqui XTTS**や**SunoのBark**が多言語かつ表現豊かなTTSを誰にでも利用可能にしている。特にBarkのMITライセンスは商用利用を明示的に許可している [^17]。大手テクノロジー企業も堅牢なTTSを提供している：AmazonとMicrosoftは多数の音声を備えたスケーラブルなサービスを提供（クラウド経由での商用利用に適している）。また、**VALL-E**や**Voicebox**のような研究上のブレークスルーは、ワンショットボイスクローニングと音声編集の技術を実証している – これらの特定モデルは一般公開されていないものの、多くの後続ツールに影響を与えた。

---

## 画像生成モデル（テキストから画像）

テキストから画像への（text-to-image）モデルは、テキストプロンプトから画像を生成する。この分野にはクローズドモデル（WebサービスやAPIで提供されることが多い）と、誰でもローカルで実行可能なフルオープンモデルが含まれる。スタイル、品質、出力のライセンスが異なる。

**表：主要画像生成モデル**

| モデル | 開発者 | 提供形態 | 主な特徴・用途 | タイプ | 商用利用 |
|--------|--------|---------|-------------|--------|---------|
| **DALL·E 3** (2023) | OpenAI | API（Azure OpenAI）& ChatGPT統合 | OpenAIの最新画像生成モデル。GPT-4との統合により複雑なプロンプトの理解に優れ、**高詳細で一貫性のある画像**を生成。ChatGPTインターフェースおよびBing Image Creator経由で利用可能。透明性のため、デフォルトで目立たないウォーターマークを出力に含む [^21]。 | 画像 | **可** – OpenAIはユーザーにDALL·E画像の**転載、販売、商品化**を許可（使用がコンテンツポリシーに従う限り）[^21]。 |
| **Stable Diffusion** (2022–2023) | Stability AI + コミュニティ | オープンウェイト（1.x, 2.x, SDXL） | 無数のスタイルで画像を生成する**オープンソース拡散モデル**。ユーザーによるファインチューニング（例：アート、リアルな写真）が可能。アプリやローカル環境で広く使用。CreativeML Open RAILライセンス – 倫理的使用制約付きの自由利用。 | 画像 | **可** – オープンライセンスに基づき**商用利用を許可** [^22]（Stability AIは年間売上100万ドル未満のユーザーにはCommunityライセンスの無料使用を許可。100万ドル超の場合はエンタープライズライセンスを取得すべき）[^22]。 |
| **Midjourney** (v5/v6, 2022–2025) | Midjourney Inc.（独立系） | アプリケーション（Discordボットサービス） | **高い美的品質**とクリエイティブでスタイリッシュな画像で知られる著名な生成アートモデル。Discordチャットインターフェース経由でアクセス（公開APIなし）。プリセットスタイルと反復的なプロンプティングを提供。アーティスト、デザイナー、マーケティングなどに利用。 | 画像 | **可** – **有料サブスクライバーは生成した画像を所有**し、商用利用可能 [^23]。（無料トライアルユーザーは非商用のCreative Commonsの使用権のみ。） |
| **Adobe Firefly** (2023) | Adobe | アプリケーション（Webアプリ & Creative Cloud） | Adobeの生成画像ファミリー（ライセンス取得済みのAdobe Stock画像で学習）。**フォトリアリスティックでブランドセーフな画像**の生成に優れる。Photoshop（Generative Fill）、Illustrator（ベクターリカラー）などに統合。AI生成を示すコンテンツ資格情報（ウォーターマーク）付き [^24]。企業向けIP安全な出力に注力。 | 画像 | **可** – ビジネス利用に**商用的に安全** [^24]。AdobeはFireflyの出力が商用利用可能であることを保証（エンタープライズプランには補償付き）[^24]。 |
| **Imagen 3** (2024) | Google DeepMind | API（Vertex AI Cloud） | Googleの最高品質テキストから画像モデル [^25]。Vertex AIで一般提供中。驚異的なディテールと最小限のアーティファクトで**リアルで高解像度の画像**を生成 [^25]。マスクベースの編集・修正およびアップスケーリングを含むビルトイン編集機能をサポート [^25]。ブランドスタイルに合わせたカスタマイズが可能。自動デジタルウォーターマークおよび安全フィルターを含む [^25]。 | 画像 | **可** – Google Cloudの顧客に提供。商用利用を意図した出力（悪用軽減のためのGoogleの安全機能付き）[^25]。 |
| **Parti & Imagen（研究版）** (2022) | Google Research | 研究プロトタイプ（非公開） | Googleの初期テキストから画像研究モデル（Parti, Imagen）。実験室環境でフォトリアリスティックな結果を達成。新しい拡散・Transformerアプローチを導入。プロダクションモデル（Imagen 3）に影響を与えたが、研究版は一般公開されなかった。 | 画像 | **不可** – 研究専用（Googleはこれらのモデルを一般公開しなかった）。 |
| **DeepFloyd IF** (2023) | Stability AI | オープンウェイト（研究モデル） | 二段階拡散（テキストから低解像度、さらに超解像度）を使用する高品質テキストから画像モデル。DALL·Eに近い忠実度を目指す。より多くの計算を必要とするが、鮮明な結果を出しテキスト処理に優れる。Hugging Faceでコミュニティ向けにリリース。 | 画像 | **可** – 寛容なライセンス（Open RAIL-M）に基づきリリース。標準的な制限（違法使用禁止など）付きで商用利用を許可。 |

**注記：** **OpenAIのDALL·Eシリーズ**はテキストから画像生成を主流にした – DALL·E 3はプロンプトアラインメントを大幅に改善し、完全な使用権を付与するユーザーフレンドリーな管理プラットフォーム（ChatGPT/Bing）経由で提供されている [^21]。**Midjourney**はアーティストの間で根強い人気を持つ。サブスクリプションモデルがクリエイターに商業的権利を付与し [^23]、デザインや広告分野での採用につながっている。オープン側では、**Stable Diffusion**がモデルウェイトを公開することで画像生成を民主化した – 無数のアプリで大量に使用され、ファインチューニングも可能で、唯一の注意点は倫理的使用ライセンスに従う必要があることである（違法・有害な画像の禁止）[^22]。**Adobe Firefly**は、著作権問題から**安全**なコンテンツを必要とする企業をターゲットにしている – ライセンス取得済みのデータで学習されているため、Fireflyの画像は商用プロジェクトに安全であることをAdobeが明示的に保証している [^24]。最後に、大手テクノロジー企業もクラウドAIスイートに画像生成を統合している：Googleの**Imagen 3**はVertex AI上で企業向けに編集ツールおよびビルトインの安全対策付きで高忠実度の画像生成を提供しており [^25]、生成AIの**責任ある**展開という業界トレンドを反映している。

---

## 動画生成モデル（テキストから動画）

生成動画モデルは急速に登場している（2024–2026年）。これらのシステムはテキストプロンプト（および時に画像入力）から短い動画クリップを生成する。動画合成は計算コストが高く、追加のコンテンツリスクを伴うため、多くが初期段階または限定的なリリース状態にある。以下は、AI生成動画の注目すべきモデルとプラットフォームである。

**表：主要動画生成モデル**

| モデル | 提供元 | 提供形態 | 主な特徴・用途 | タイプ | 商用利用 |
|--------|--------|---------|-------------|--------|---------|
| **Sora** (Gen-1: 2024, Gen-2: 2025) | OpenAI | ChatGPTプラグイン/アプリ（クローズドベータ） | OpenAIのテキストから動画モデル [^26] – プロンプトから短い動画クリップ（最大約1分）を生成 [^26]。**既存動画の延長**（クリップの続き）も可能 [^26]。共有用のソーシャルメディア風アプリと統合。広範な学習データを使用（オプトアウトに対応）し、出力に可視ウォーターマークを埋め込む [^26]。Gen-2で品質・ディテールが向上。 | 動画 | **不可（限定的）** – 一部のChatGPT Plusユーザー（米国/カナダ）のみが非商用利用（ウォーターマーク付き出力 [^26]）で利用可能 [^26]。公開APIなし。ビジネス利用にはまだライセンスされていない。 |
| **Runway Gen-2** (2023) | Runway ML（スタートアップ） | Webアプリ & API（クラウドサービス） | **マルチモーダル**動画生成 – テキストまたは画像+テキストプロンプトから4〜8秒の動画を作成。比較的安定した一貫性のある結果で知られ、様々なスタイル（実写、アクション、アニメーション）に対応。Runwayからの継続的なアップデート（動画編集AIツールも提供）。 | 動画 | **可** – Runway上で作成したコンテンツは**制限なく利用者のもの** [^27]（Free, Std, Proプランに商業的権利を含む）[^27]。 |
| **Pika Labs (Pika 2.2)** (2024) | Pika Labs（スタートアップ） | Webプラットフォーム（クラウドAPI） | 人気の**テキストから動画ジェネレーター**。Web/Discordボット経由で利用可能。最大約10秒のHD（720p/1080p）動画を生成 [^28]。短いクリップの高速生成（ほぼリアルタイム）に注力 [^29]。開始/終了フレーム指定などの制御機能を提供し、ストーリーテリングの質を向上。ソーシャルメディアコンテンツに広く利用。 | 動画 | **可** – 商用利用が許可 [^29]。（Pika Labsは資金調達を行い、クリエイター/企業向けに動画コンテンツをマーケティング。） |
| **Luma AI – Ray 2** (2024) | Luma Labs（スタートアップ） | Webアプリ（"Dream Machine"）& API（Bedrock） | 映画的なリアリズムを重視した**高品質テキストから動画**モデル [^30]。5〜10秒の動画を約10秒で生成 [^30]。複数の被写体やカメラの動きを含む複雑なシーンを処理。Ray 2はテキストおよび/または画像入力を受け付け、キャラクターやモーションの一貫性を維持 [^30]。LumaのプラットフォームおよびAWS Bedrock経由で開発者にも提供 [^30]。 | 動画 | **可** – Ray 2は商用利用向けに提供（Lumaはプロシューマーおよび企業をターゲット）。API経由で利用可能（AWSパートナーシップ）、ビジネスデプロイメント向けにライセンス。 |
| **Kuaishou Kling 2.0** (2025) | Kuaishou（中国） | アプリ & API（招待制ベータ） | **激しい動き**のシーン（スポーツ、ダンス、アクション）に特化したテキストから動画モデル。Kuaishou（大手動画プラットフォーム）が開発。優れた物理演算と動的一貫性で知られ、速い動きを多くの競合より上手に処理 [^31] [^32]。社内で動画エフェクトに使用。クリエイター向けに限定ベータ。 | 動画 | **限定的** – クローズドベータで利用可能。Kuaishouのプラットフォームおよびパートナー向け。（**技術**自体は商用提供される可能性が高く、Kuaishouはコンテンツ制作向けにKlingをマーケティング。） |
| **MiniMax Hailuo** (2025) | MiniMax（中国） | API（プライベートベータ） | 中国のテキストから動画モデル（「海螺」= 巻貝の意）。スタートアップMiniMaxが開発。**多言語プロンプト**をサポートし、**多言語理解**を重視した短い動画を生成。幅広いスタイル（リアル系とCGの両方）を目指す。現在パートナーとテスト中。 | 動画 | **可** – おそらく（MiniMaxは商用利用向けと位置づけ）。報告によると、生成サービスの商用利用が許可されている [^29]。 |
| **Google Veo** (2024) | Google DeepMind | Vertex AI（プライベートプレビュー） | Googleの最先端動画モデル [^25] – テキストまたは画像プロンプトから**HD動画を生成**。長いクリップでの視覚的一貫性とリアルな動きの維持に優れる。様々な映画的スタイルをサポート [^25]。マーケティングおよびメディアコンテンツ制作（例：ストーリーボードやスクリプトから動画への変換）を目的とする。Imagen 3同様のセーフティ機能（ウォーターマーク、コンテンツフィルター）を搭載 [^25]。 | 動画 | **限定的** – VeoはVertex AI上で**プライベートプレビュー**中 [^25]。最終的には企業向け利用を想定（例：Agodaなどのクライアントがテスト中 [^25]）。ただし現在のアクセスは招待制（Google Cloudの担当者経由）[^25]。 |
| **Amazon Nova Reel** (2024) | Amazon AWS | API（Amazon Bedrock） | AWS上の**テキスト・画像から動画**モデル [^33]。最大**2分の動画**を生成可能（6秒セグメントを結合、720p/24fps）[^33]。**マルチショットストーリーボーディング**が可能 – ユーザーが各セグメントにシーンプロンプトを提供 [^33]。AWSワークフローとの統合によるプロフェッショナルなコンテンツ制作向けに設計（AI生成フレームを検出するコンテンツプロベナンスツール付き [^33]）。 | 動画 | **可** – AWSの商用顧客向けに提供。Amazonは企業利用を重視（プロベナンスウォーターマークおよびBedrock利用規約による**IP補償**付き）。 |

**注記：** 2025年までに、生成動画は**急速に進化**している。**Runway Gen-2**のような初期リーダーは、クリエイティブプロフェッショナルにAI生成動画の完全な権利を付与したアクセスを開放し [^27]、ミュージックビデオや広告でGen-2のクリップがすでに使用されている。新興スタートアップ（**Pika Labs、Luma AI**）は、マーケティングやデザインに適した短いクリップの品質とスピードを追求している。**2025年のMedium記事の調査**では、Runway、Pika、**Kling、Hailuo、Ray2**がすべて商用利用を許可していることが指摘されている [^29]。一方、**OpenAIのSora**やGoogleの初期**Veo**リリースのような一部の大規模研究所モデルは、安全性と研究段階の懸念からより制限的であった [^29]。実際、**Sora**の出力にはウォーターマークが付き、ChatGPTユーザー間での非商用的な共有を意図している [^26]。クラウドプロバイダーは動画生成を統合しつつある：**GoogleのVeo**と**AWSのNova Reel**は企業向けコンテンツクリエイターをターゲットに、制御性（ストーリーボード入力、編集）と責任あるAI（ウォーターマーク、データガバナンス）を重視している [^25]。生成動画は長さと忠実度の両面で進歩を続け、安全性と品質の向上に伴い、より広範な商用展開が期待される。

---

## 出典

上記の情報は、各モデルの最新のドキュメント、公式発表、研究論文、ライセンス条項（OpenAI、Anthropic、Meta、Google、Microsoft、Stability AIなど）から作成されている [^5] [^6] [^21] [^22] [^23] [^24] [^25] [^29]。各モデルの利用可能性と使用ポリシーは2026年初頭時点のものであり、今後のリリースにより変更される可能性がある。

---

## 脚注・参照

[^1]: GPT-4 released: new OpenAI 'multi-modal' model can read images — https://www.techmonitor.ai/digital-economy/ai-and-automation/gpt-4-openai-multimodal-chatgpt
[^2]: Copyright in the Generative AI Era - LinkedIn — https://www.linkedin.com/pulse/copyright-generative-ai-era-amita-kapoor-wjkbc
[^3]: OpenAI's long-awaited GPT-5 model nears release | Reuters — https://www.reuters.com/business/retail-consumer/openais-long-awaited-gpt-5-model-nears-release-2025-08-06/
[^4]: GPT-5 - Wikipedia — https://en.wikipedia.org/wiki/GPT-5
[^5]: Claude 2 \ Anthropic — https://www.anthropic.com/news/claude-2
[^6]: What Is Llama 2? | IBM — https://www.ibm.com/think/topics/llama-2
[^7]: Google launches a PaLM API and injects AI chatbot tech into ... — https://www.emarketer.com/content/google-launches-palm-api-injects-ai-chatbot-tech-workspace
[^8]: Google introduces Gemini 2.0: A new AI model for the agentic era — https://blog.google/innovation-and-ai/models-and-research/google-deepmind/google-gemini-ai-update-december-2024/
[^9]: the legal aspects of licensing for commercial purposes - Xebia — https://xebia.com/blog/large-language-models-the-legal-aspects-of-licensing-for-commercial-purposes/
[^10]: Falcon, the New Open Source Commercial LLM, Explained — https://www.deeplearning.ai/the-batch/falcon-the-new-open-source-commercial-llm-explained/
[^11]: Cohere targets global enterprises with new highly multilingual Command A model requiring only 2 GPUs | VentureBeat — https://venturebeat.ai/cohere-targets-global-enterprises-with-new-highly-multilingual-command-a-model-requiring-only-2-gpus
[^12]: OpenAI Rival AI21 Launches Jurassic-2 Customizable Language ... — https://aibusiness.com/nlp/openai-rival-ai21-launches-jurassic-2-customizable-language-model-
[^13]: Do You Own the Lyrics You Create with Claude? - CometAPI — https://www.cometapi.com/do-you-own-the-lyrics-you-create-with-claude/
[^14]: ElevenLabs — A Complete List of Must-Know GenFM Terms — https://elevenlabs.io/studio-terms
[^15]: coqui/XTTS-v2 · Hugging Face — https://huggingface.co/coqui/XTTS-v2
[^16]: suno-ai/bark: Text-Prompted Generative Audio Model - GitHub — https://github.com/suno-ai/bark
[^17]: Suno AI Bark AI Reviews: Use Cases, Pricing & Alternatives — https://www.futurepedia.io/tool/suno-ai-bark
[^18]: VALL-E — https://www.microsoft.com/en-us/research/project/vall-e-x/
[^19]: Home | VoiceBox — https://voicebox.metademolab.com/
[^20]: Introducing Voicebox: The first generative AI model for speech to ... — https://ai.meta.com/blog/voicebox-generative-ai-model-speech/
[^21]: What Is Dall-E 2 and How to Use Dall-E 2 in Marketing? - Attention Insight — https://attentioninsight.com/what-is-dall-e-2-and-how-to-use-dall-e-2/
[^22]: Stability AI License — Stability AI — https://stability.ai/license
[^23]: Using Images & Videos Commercially – Midjourney — https://docs.midjourney.com/hc/en-us/articles/27870375276557-Using-Images-Videos-Commercially
[^24]: Adobe Firefly | Comprehensive & Commercially Safe AI Content Creation for Businesses — https://business.adobe.com/products/firefly-business/firefly-ai-approach.html
[^25]: Google Introduces Veo and Imagen 3 for Advanced Media Generation on Vertex AI - InfoQ — https://www.infoq.com/news/2024/12/veo-imagen-vertex-ai/
[^26]: Sora (text-to-video model) - Wikipedia — https://en.wikipedia.org/wiki/Sora_(text-to-video_model)
[^27]: Usage rights – Runway — https://help.runwayml.com/hc/en-us/articles/18927776141715-Usage-rights
[^28]: Pika 2.1: Professional Text-to-Video AI Generator | fal — https://fal.ai/models/fal-ai/pika/v2.1/text-to-video
[^29]: Top 8 AI Video Generators in 2025: Runway, Kling, Sora, Ray2, and More Compared for Creators & Businesses | Medium — https://renecoburger.medium.com/ai-video-in-2025-a-creators-guide-to-ray2-runway-gen-2-kling-sora-veo-and-nova-reel-d207b1323e2b
[^30]: Luma AI Launches Ray 2 to Create Videos From Text and Images — https://thelettertwo.com/2024/12/04/luma-ai-introduces-ray-2-model-enabling-video-creation-from-text-and-images-in-seconds/
[^31]: Kling AI: AI Image&Video Maker - Apps on Google Play — https://play.google.com/store/apps/details?id=kling.ai.video.chat&hl=en_US
[^32]: Kling AI Video Generator: Image/Text to Video with Kling 2.1 Free — https://www.easemate.ai/kling-ai-video-generator
[^33]: Generating videos with Amazon Nova Reel - Amazon Nova — https://docs.aws.amazon.com/nova/latest/userguide/video-generation.html
