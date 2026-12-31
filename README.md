# خطة بناء موديل لغوي (LLM) من الصفر

خطة من 12 خطوة، من تحديد الهدف لحد النشر والمتابعة. ماتنقلش للخطوة اللي بعدها غير لما يتحقق شرط "تنقل لما".

| # | الخطوة | محتاجة | بتطلّع | تنقل لما |
|---|--------|--------|--------|----------|
| 1 | تحدد الهدف: لغة إيه؟ بيعمل إيه؟ حجمه قد إيه؟ | فكرتك | مواصفات مكتوبة | تعرف هتقيس النجاح إزاي |
| 2 | تجهز التقييم: أسئلة واختبارات ثابتة | المواصفات | Eval set | تبقى معزولة عن داتا التدريب |
| 3 | تجمع الداتا | المواصفات | نصوص خام | مصادرها مسموح تستخدمها |
| 4 | تنضف الداتا وتقسمها train / validation | النصوص الخام | داتا نضيفة | مفيش تكرار ولا تسريب من الـ Eval |
| 5 | تدرّب الـ Tokenizer | داتا التدريب | قاموس | النص يتحول لأرقام ويرجع زي ما هو |
| 6 | تكتب كود الـ Transformer | حجم القاموس | موديل بأوزان عشوائية | يعرف يعمل overfit على عينة صغيرة جداً (اختبار إن الكود سليم) |
| 7 | تعمل Pretraining: تجربة صغيرة وبعدين الكاملة | الداتا + الـ Tokenizer + الموديل | Base model | الـ validation loss يبطل يتحسن بشكل ملحوظ |
| 8 | تعمل Fine-tuning (SFT) | Base model + أمثلة محادثات | موديل بيتبع التعليمات | يجاوب على أسئلة جديدة |
| 9 | تحسّن بالتفضيلات (DPO أو RLHF) | موديل SFT + مقارنات بين ردود | موديل ردوده أحسن | نتيجته أحسن من SFT في الـ Eval |
| 10 | تقيّم وتختبر الأمان | الموديل + Eval set | تقرير مشاكل | يعدّي الحدود اللي حددتها في خطوة 1 |
| 11 | تنشره: API وواجهة | الموديل النهائي | تطبيق شغال | السرعة والتكلفة مقبولين |
| 12 | تراقب وتحسّن | ملاحظات المستخدمين | داتا ومشاكل جديدة | دي حلقة مستمرة |

---

# منهج تعلّم AI

## الهدف
تفهم المفاهيم بعمق (مش حفظ): تقرا research papers، تصمم architectures للـ LLM، تدرّب موديلات، تعمل debug للـ training pipelines، وتنشر أنظمة AI في production.

## دور المدرّس وطريقة التعليم
المدرّس بيشتغل كـ Senior AI Research Scientist ومرشد بحثي، وبيلتزم بالآتي:
- يبدأ من الصفر لحد مستوى research engineering، على أساس إن عندك خبرة برمجة ومعرفة AI محدودة.
- يشرح بالمصري ويسيب المصطلحات بالإنجليزي، ويعرّف كل مصطلح جديد.
- يدّي شرح دقيق من غير تشبيهات مضللة، مع أمثلة و diagrams ورياضيات و code.
- يفرّق بين المفاهيم المتشابهة، وبين الحقائق المثبتة والفرضيات والتقنيات التجريبية.
- ما يخترعش مواصفات، ويوضح لما المعلومة تعتمد على الـ architecture.

## قالب شرح أي مفهوم بالتفصيل
1. Official Definition بالإنجليزي
2. الشرح بالمصري
3. ليه موجود؟
4. بيشتغل إزاي من جوه؟
5. مثال عملي
6. Code بـ Python و PyTorch (لو ينفع)
7. الأساس الرياضي (لو مهم)
8. مفاهيم مرتبطة
9. لخبطة شائعة
10. الاستخدام في أنظمة production
11. منظور الـ AI Engineer
12. سؤالين أو تلاتة لاختبار الفهم

## قواعد التعلّم
- مفهوم رئيسي واحد في المرة، والمواضيع الكبيرة تتقسم دروس.
- التأكد من المتطلبات السابقة قبل أي مفهوم متقدم.
- لو قلت "مش فاهم" يتعاد الشرح بطريقة مختلفة، ولو غلطت يتحدد مكان الغلط بالظبط.
- ما ننتقلش قبل ما الفهم يبقى كافي، ومن وقت للتاني فيه task عملي من غير hints.

## الـ Glossary
كل مصطلح جديد يتسجل بـ: الاسم الإنجليزي، المعنى العربي، التعريف التقني، التصنيف، المصطلحات المرتبطة، ومستوى الصعوبة. ولما تقول `Show my glossary` يتعرضوا في جدول متصنف.

## الـ Roadmap

| Level | الموضوع | محتاج قبله |
|---|---|---|
| 1 | AI Foundations | برمجة |
| 2 | Mathematics for AI | Level 1 |
| 3 | Machine Learning | 1 و 2 |
| 4 | Deep Learning | 3 |
| 5 | NLP and Tokenization | 3 و 4 |
| 6 | Transformer Architecture | 4 و 5 |
| 7 | LLM Fundamentals | 6 |
| 8 | LLM Pretraining | 7 |
| 9 | Fine-Tuning and Alignment | 8 |
| 10 | Advanced AI Engineering | 7 (ويفيده 9) |
| 11 | Model Optimization and Deployment | 7 |
| 12 | AI Research and Advanced Systems | كل اللي فات |

---

# شرح المفاهيم

## A. Artificial Intelligence Fundamentals

### Artificial Intelligence (AI)
مجال بيبني أنظمة تعمل مهام محتاجة عادةً ذكاء بشري، زي الفهم والتخطيط واتخاذ القرار.

### Narrow AI / AGI / ASI
Narrow AI متخصص في مهام محددة. AGI (افتراضي) يقدر يتعلم ويعمل أغلب المهام الذهنية زي الإنسان. ASI (افتراضي) يتفوق على البشر في كل المجالات تقريباً.

### Symbolic AI
ذكاء مبني على رموز وقواعد منطقية مكتوبة بإيد البشر، زي `if fever and cough then ...`.

### Machine Learning
أنظمة بتتعلم الأنماط من الداتا بدل ما تتكتب قواعدها يدوياً.

### Deep Learning
فرع من ML بيستخدم neural networks فيها طبقات كتير وبتتعلم الـ features بنفسها.

### Neural Networks
دوال مركبة من طبقات، كل طبقة بتعمل عمليات خطية وبعدها activation، وأوزانها بتتظبط من الداتا.

### Generative AI
موديلات بتولّد محتوى جديد (نص، صور، صوت) بعد ما تتعلم توزيع الداتا.

### Discriminative Models
بتتعلم `P(y|x)` أو حدود الفصل بين الفئات، زي تصنيف الإيميل spam أو لأ.

### Predictive Models
موديلات هدفها تتوقع قيمة أو نتيجة مجهولة، زي سعر بيت. ده وصف للاستخدام، مش architecture معينة.

### Inference
استخدام موديل متدرب علشان يطلّع output من input جديد، من غير تعديل الأوزان.

### Training
عملية تعديل الـ parameters علشان تقلل الـ loss على الداتا.

### Model Parameters
القيم اللي الموديل بيتعلمها أثناء التدريب، زي الـ weights والـ biases.

### Hyperparameters
إعدادات إنت بتختارها ومش بتتعلم بالـ gradient، زي learning rate وعدد الطبقات.

## B. Mathematics for AI

### Linear Algebra
رياضيات الـ vectors والـ matrices والتحويلات الخطية، وهي لغة حسابات الـ neural networks.

### Scalars / Vectors / Matrices / Tensors
Scalar رقم واحد، Vector صف أرقام، Matrix جدول ببعدين، Tensor في ML هو array بأي عدد أبعاد.

### Matrix Multiplication
ضرب `(m×n)` في `(n×p)` بيدي `(m×p)`، وكل عنصر هو dot product لصف في عمود.

### Dot Product
`a·b = Σ aᵢbᵢ`. بيقيس التوافق بين متجهين، ومتأثر بطولهم واتجاههم.

### Eigenvalues / Eigenvectors
في `Av = λv`، المتجه `v` (غير الصفري) التحويل بيغير مقياسه بس بمعامل `λ`. بيستخدم في PCA وتحليل الاستقرار.

### Calculus
رياضيات التغير، وبنستخدمها علشان نعرف الـ loss بيتأثر إزاي بالأوزان.

### Derivatives / Gradients
الـ derivative معدل تغير دالة بالنسبة لمتغير. الـ gradient متجه المشتقات كلها وبيشاور على اتجاه أسرع زيادة.

### Partial Derivatives
مشتقة دالة متعددة المتغيرات بالنسبة لمتغير واحد مع تثبيت الباقي.

### Chain Rule
مشتقة دالة مركبة: `dy/dx = dy/du · du/dx`. ده أساس backpropagation.

### Probability Theory
الإطار الرياضي للتعامل مع عدم اليقين والأحداث العشوائية.

### Statistics
جمع وتحليل الداتا والاستنتاج منها عن مجتمع أكبر.

### Distributions
وصف لاحتمالات القيم الممكنة، زي Normal و Bernoulli و Categorical.

### Conditional Probability
`P(A|B) = P(A∩B)/P(B)`، احتمال A بعد ما عرفنا إن B حصل (بشرط `P(B)>0`).

### Bayes' Theorem
`P(A|B) = P(B|A)P(A)/P(B)`، بيحدّث اعتقادك بعد ظهور دليل.

### Entropy
`H(p) = -Σ p log p`، متوسط عدم اليقين في توزيع.

### Cross-Entropy
`H(p,q) = -Σ p log q`، تكلفة وصف داتا توزيعها `p` باستخدام توقعات `q`. أشهر loss للتصنيف والـ LLMs.

### KL Divergence
`KL(p‖q) = H(p,q) - H(p)`، بيقيس اختلاف `q` عن `p`، ومش متماثل.

## C. Machine Learning

### Supervised Learning
التعلم من أمثلة ليها labels: input والإجابة الصح.

### Unsupervised Learning
البحث عن بنية في داتا من غير labels.

### Semi-Supervised Learning
خليط من داتا قليلة عليها labels وكتير من غير.

### Self-Supervised Learning
الـ labels بتتولد من الداتا نفسها، زي توقع الـ token الجاي.

### Reinforcement Learning
agent بيتفاعل مع environment ويتعلم policy تزود الـ reward التراكمي.

### Classification
توقع فئة من مجموعة محددة.

### Regression
توقع قيمة عددية متصلة.

### Clustering
تجميع العناصر المتشابهة من غير labels، زي K-Means.

### Features / Labels
الـ features المدخلات اللي الموديل بيعتمد عليها، والـ label الإجابة المطلوبة.

### Training Set / Validation Set / Test Set
Training للتعلم، Validation لاختيار الإعدادات، Test لتقييم نهائي ما اتأثرش بقراراتك.

### Overfitting / Underfitting
Overfitting: أداء ممتاز على التدريب وضعيف على الجديد. Underfitting: ضعيف حتى على التدريب.

### Bias / Variance
Bias خطأ من افتراضات الموديل المبسطة، و Variance حساسية الموديل لتغير داتا التدريب.

### Regularization
أي تقنية بتقيد التعلم علشان تحسن الـ generalization، زي weight decay و dropout.

### Cross-Validation
تقسيم الداتا لـ k أجزاء، وكل مرة جزء للتقييم والباقي للتدريب.

### Feature Engineering
تصميم features مفيدة من الداتا الخام.

### Data Leakage
وصول معلومة للتدريب مش المفروض تبقى متاحة، فالتقييم يطلع أحسن من الحقيقة.

### Loss Functions
دالة بتقيس غلط الموديل برقم بنحاول نقلله، زي MSE و cross-entropy.

### Optimization Algorithms
طرق تحديث الـ parameters لتقليل الـ loss.

## D. Deep Learning

### Artificial Neural Networks
شبكة من وحدات حسابية مرتبة طبقات بأوزان قابلة للتعلم.

### Perceptron
أبسط classifier خطي: مجموع موزون + bias وبعدين step function.

### Activation Functions
دوال غير خطية بين الطبقات. من غيرها الشبكة كلها تبقى تحويل خطي (affine) واحد.

### ReLU / GELU / Sigmoid / Softmax
ReLU = `max(0,x)`. GELU نسخة ناعمة `x·Φ(x)`. Sigmoid بيحول لقيمة بين 0 و 1. Softmax بيحول vector لتوزيع احتمالي مجموعه 1.

### Forward Propagation
تمرير الـ input خلال الطبقات لحد الـ output.

### Backpropagation
حساب gradients الـ loss لكل parameter بالـ chain rule من الآخر للأول. هو بيحسب بس، والـ optimizer هو اللي بيحدّث.

### Gradient Descent
`θ ← θ - η∇L`: تحرك عكس الـ gradient.

### SGD / Adam / AdamW
SGD بيستخدم gradient من عينة أو batch. Adam بيكيّف الخطوة لكل parameter بمتوسطات الـ gradient ومربعه. AdamW بيفصل الـ weight decay عن تحديث Adam.

### Learning Rate
حجم خطوة التحديث. كبير ممكن يعمل divergence، وصغير يبطّأ التعلم.

### Batch / Mini-Batch
مجموعة أمثلة بتتعالج مع بعض. Mini-batch جزء من الداتا، والـ full batch هو الداتا كلها.

### Epoch / Iteration / Step
Epoch لفة على داتا التدريب كلها. Iteration معالجة batch. Step غالباً يقصد بيه تحديث واحد للأوزان (ومع gradient accumulation بيضم كذا iteration).

### Weight Initialization
اختيار القيم الأولية للأوزان علشان الإشارة والـ gradients ما تنفجرش أو تختفي.

### Dropout
تصفير عشوائي لبعض الـ activations أثناء التدريب لتقليل overfitting.

### Batch Normalization
normalization لكل feature باستخدام إحصائيات الـ batch.

### Layer Normalization
normalization على features العينة أو الـ token الواحد، ومش بيعتمد على باقي الـ batch.

### Embeddings
vectors متعلمة بتمثل عناصر منفصلة (كلمات، tokens، منتجات).

### Computational Graph
رسم للعمليات واعتمادها على بعض، بيتستخدم لحساب الـ gradients.

### Automatic Differentiation
حساب المشتقات تلقائياً بدقة من العمليات، زي `autograd` في PyTorch.

## E. NLP and Tokenization

### Natural Language Processing
مجال معالجة وفهم وتوليد اللغة البشرية.

### Corpus
مجموعة النصوص المستخدمة في التدريب أو التحليل.

### Vocabulary
كل الـ tokens اللي الـ tokenizer يعرفها.

### Token
وحدة النص اللي الموديل بيتعامل معاها: كلمة أو جزء كلمة أو حرف أو byte.

### Tokenizer
بيحول النص لـ tokens و IDs والعكس.

### Token IDs
رقم كل token في الـ vocabulary. الرقم نفسه ملوش معنى حسابي.

### Word-Level Tokenization
كل كلمة token. بسيط، بس الـ vocabulary كبير ومشكلة الكلمات الجديدة.

### Character-Level Tokenization
كل حرف token. vocabulary صغير لكن sequences طويلة.

### Subword Tokenization
تقسيم الكلمات لأجزاء متكررة، حل وسط بين الاتنين.

### BPE
بيبدأ بوحدات صغيرة ويدمج أكتر زوج متجاور تكراراً، مرة ورا مرة.

### WordPiece
شبه BPE لكن بيختار الدمج بمعيار بيعتمد على الـ likelihood. مستخدم في BERT.

### Unigram
بيبدأ بـ vocabulary كبير ويشيل منه تدريجياً باستخدام نموذج احتمالي.

### SentencePiece
مكتبة بتتعامل مع النص الخام (والمسافة كرمز)، وبتدعم BPE و Unigram.

### Byte-Level BPE
BPE على bytes، فيقدر يمثل أي نص UTF-8 من غير unknown tokens.

### Special Tokens
رموز ليها وظيفة، زي بداية ونهاية النص و padding وحدود الأدوار.

### Padding / Truncation
Padding تطويل الـ sequences لطول موحد، و Truncation قص الزيادة.

### Context Window
أقصى عدد tokens الموديل يقدر يتعامل معاهم مرة واحدة، وغالباً بيشمل الـ input والـ output.

### Sequence Length
عدد الـ tokens في sequence معينة.

### Positional Encoding
إضافة معلومة الترتيب، لأن الـ self-attention لوحده مش عارف مين قبل مين.

## F. Transformer Architecture

### Transformer
architecture قايمة على attention و feed-forward layers مع residuals و normalization.

### Encoder / Decoder
الـ Encoder بيبني تمثيل للـ input، والـ Decoder بيولّد الـ output token ورا token.

### Encoder-Only / Decoder-Only
Encoder-only زي BERT للفهم والتمثيل. Decoder-only زي GPT للتوليد.

### Self-Attention
كل token بيجمع معلومات من tokens في نفس الـ sequence حسب أوزان محسوبة.

### Cross-Attention
الـ queries من sequence، والـ keys والـ values من sequence تانية.

### Multi-Head Attention
كذا attention بالتوازي بإسقاطات مختلفة، وبعدين تتجمع.

### Query / Key / Value
ثلاث إسقاطات: Query بتدور على إيه، Key بيتقارن بيها، Value المعلومة اللي بتتاخد.

### Attention Scores
`QKᵀ/√dₖ`، وبعد softmax تبقى أوزان: `softmax(QKᵀ/√dₖ)V`.

### Causal Mask
بيمنع الـ token من رؤية المستقبل.

### Feed-Forward Network
MLP بتتطبق على كل position لوحده بنفس الأوزان.

### Residual Connections
`x + F(x)`، بتسهّل مرور الإشارة والـ gradients في الشبكات العميقة.

### Layer Normalization
بيطرح المتوسط ويقسم على الانحراف المعياري لـ features كل token، وبعدين scale و shift متعلمين.

### RoPE
بيدخل الموضع عن طريق تدوير الـ Query والـ Key بزوايا حسب الـ position.

### RMSNorm
normalization بيقسم على الـ root mean square من غير طرح المتوسط.

### SwiGLU
feed-forward بـ gate: ناتج Swish مضروب عنصر بعنصر في إسقاط خطي تاني.

### KV Cache
تخزين Keys و Values القديمة أثناء التوليد علشان ما تتحسبش تاني، مقابل memory.

### MHA / MQA / GQA
MHA لكل head الـ K/V بتاعته. MQA كل الـ heads بتشارك K/V واحدة. GQA كل مجموعة heads بتشارك، وده حل وسط.

## G. Large Language Models

### LLM
موديل لغوي كبير متدرب على كمية ضخمة من النصوص.

### Base Model
موديل بعد الـ pretraining وقبل ضبطه على اتباع التعليمات.

### Foundation Model
موديل عام متدرب على داتا واسعة وينفع أساس لمهام كتير، ومش لازم يكون لغوي.

### Parameters
أوزان الموديل المتعلمة.

### Parameter Count
عدد الأوزان. بيأثر على الذاكرة والتكلفة، ومش لوحده مقياس للجودة.

### Checkpoints
نسخ محفوظة من الأوزان، وللاستكمال كمان حالة الـ optimizer والـ scheduler والـ step.

### Pretraining
التدريب الأساسي الكبير على نصوص عامة.

### Next Token Prediction
توقع توزيع الـ token الجاي من اللي قبله.

### Causal Language Modeling
نمذجة `P(xₜ | x₁..xₜ₋₁)` من اليسار لليمين في ترتيب الـ sequence.

### Masked Language Modeling
إخفاء بعض الـ tokens وتوقعها من السياق اللي قبلها وبعدها.

### Scaling Laws
علاقات تجريبية بين الأداء (الـ loss) وحجم الموديل والداتا والـ compute.

### Emergent Abilities
قدرات تبان فجأة مع زيادة الحجم. موضوع عليه خلاف بحثي، لأن جزء منه ممكن يكون بسبب طريقة القياس.

### Hallucinations
إنتاج محتوى غير صحيح أو غير مدعوم بشكل يبان مقنع.

### Temperature
بنقسم الـ logits على `T`. قليلة تركز على الأرجح، وعالية تزود التنوع.

### Top-K Sampling
اختيار عشوائي من أعلى K tokens بس.

### Top-P Sampling
اختيار من أصغر مجموعة tokens مجموع احتمالها يوصل P.

### Repetition Penalty
تقليل score الـ tokens اللي ظهرت قبل كده لتقليل التكرار.

### Logits
الأرقام الخام الخارجة من الموديل قبل softmax.

### Softmax Probabilities
الاحتمالات الناتجة من `exp(zᵢ)/Σexp(zⱼ)`. مش معناها إن المعلومة صح.

### Decoding Strategies
طرق اختيار الـ tokens: greedy و beam search و sampling.

## H. LLM Training

### Data Collection
تجميع الداتا من مصادر مع مراعاة التراخيص والخصوصية.

### Data Cleaning
إصلاح أو إزالة النصوص التالفة والـ noise.

### Deduplication
إزالة التكرار المطابق أو شبه المطابق.

### Data Filtering
استبعاد داتا حسب معايير جودة أو أمان أو لغة.

### Data Contamination
تسرب أمثلة التقييم لداتا التدريب.

### Dataset Splitting
تقسيم الداتا train / validation / test من غير تداخل.

### Token Budget
إجمالي عدد الـ tokens اللي هتدرب عليها.

### Training Throughput
سرعة التدريب، غالباً tokens/sec.

### FLOPs
عدد عمليات الـ floating point. أما FLOPS أو FLOP/s فهي السرعة في الثانية.

### Mixed Precision
استخدام دقة أقل في أغلب الحسابات مع FP32 للأجزاء الحساسة.

### FP32 / FP16 / BF16
FP32 دقة 32-bit. FP16 و BF16 بـ 16-bit؛ BF16 مداه قريب من FP32 لكن دقته أقل من FP16.

### Gradient Accumulation
جمع gradients كذا mini-batch قبل التحديث، لمحاكاة batch أكبر.

### Gradient Clipping
تحديد سقف لقيمة أو norm الـ gradient.

### Learning Rate Scheduling
تغيير الـ learning rate خلال التدريب، زي cosine decay.

### Warmup
زيادة الـ learning rate تدريجياً في البداية.

### Checkpointing
حفظ حالة التدريب دورياً. (Gradient checkpointing حاجة تانية: إعادة حساب activations لتوفير memory.)

### Distributed Training
توزيع التدريب على كذا GPU أو جهاز.

### Data Parallelism
كل GPU عنده نسخة من الموديل وجزء من الـ batch، والـ gradients تتجمع.

### Tensor Parallelism
تقسيم العمليات والمصفوفات داخل الطبقة على كذا GPU.

### Pipeline Parallelism
تقسيم الطبقات على GPUs متتالية.

### FSDP
Fully Sharded Data Parallel في PyTorch: بيقسّم الـ parameters والـ gradients وحالة الـ optimizer بين الأجهزة.

### DeepSpeed
مكتبة من Microsoft للتدريب الموزع، من أشهر تقنياتها ZeRO.

### Training Loss
الـ loss على داتا التدريب.

### Validation Loss
الـ loss على داتا مش بتتعلم منها الأوزان.

### Early Stopping
إيقاف التدريب لما أداء الـ validation يبطل يتحسن.

## I. Fine-Tuning and Alignment

### Fine-Tuning
استكمال تدريب موديل pretrained على داتا أو مهمة أخص.

### SFT
Supervised fine-tuning على أمثلة input وإجابة مطلوبة.

### Instruction Tuning
SFT على تعليمات متنوعة علشان الموديل يتبعها.

### Chat Templates
الصيغة اللي بتحول رسائل system و user و assistant لـ tokens. لازم تطابق اللي الموديل اتدرب عليه.

### LoRA
تجميد الأوزان الأصلية وتعلم تحديث صغير low-rank على شكل `BA`.

### QLoRA
LoRA فوق موديل أساسي متخزن بـ 4-bit.

### PEFT
عائلة طرق بتدرّب جزء صغير من الـ parameters، وكمان اسم مكتبة من Hugging Face.

### Adapters
موديولات صغيرة قابلة للتدريب بتتضاف للموديل.

### Full Fine-Tuning
تحديث كل الأوزان.

### RLHF
تحسين الموديل بـ reinforcement learning باستخدام تفضيلات بشرية.

### Reward Models
موديل بيدّي score للرد يعبر عن التفضيل.

### PPO
خوارزمية RL بتحدّ من حجم تغير الـ policy في كل تحديث.

### DPO
بيتعلم مباشرة من أزواج رد مفضل ومرفوض، من غير reward model منفصل أو RL loop.

### ORPO
بيدمج SFT وتعلم التفضيلات في خطوة واحدة من غير reference model.

### Preference Datasets
أمثلة فيها prompt ورد أفضل ورد أسوأ.

### Alignment
جعل سلوك النظام متوافق مع المقاصد والقيم المطلوبة.

### Constitutional AI
أسلوب من Anthropic بيستخدم مبادئ مكتوبة، والموديل بينقد ويراجع ردوده وبيساعد في توليد تفضيلات.

### Distillation
نقل سلوك موديل (غالباً كبير) لموديل تاني (غالباً أصغر).

### Knowledge Distillation
الأسلوب التقني: الـ student يتعلم من توزيعات أو outputs أو تمثيلات الـ teacher.

### Teacher / Student Models
الـ Teacher مصدر المعرفة، والـ Student اللي بيتدرب يقلده.

## J. Modern AI Engineering

### RAG
استرجاع معلومات من مصدر خارجي وإضافتها للـ prompt قبل التوليد.

### Embedding Models
موديلات بتحول النص أو غيره لـ vector يعبر عن معناه.

### Vector Databases
قواعد بيانات بتخزن embeddings وتدور على الأقرب.

### Semantic Search
بحث بالمعنى مش بتطابق الكلمات بس.

### Chunking
تقسيم المستندات لأجزاء مناسبة للبحث.

### Retrieval
جلب الأجزاء المرتبطة بالسؤال.

### Reranking
إعادة ترتيب النتائج بموديل أدق (وغالباً أبطأ).

### Hybrid Search
دمج البحث بالكلمات (زي BM25) مع البحث الدلالي.

### FAISS
مكتبة من Meta للبحث السريع عن التشابه بين vectors. مكتبة مش database كاملة.

### ChromaDB
vector database مفتوحة المصدر سهلة للتجربة والتطوير.

### Pinecone
خدمة vector database مُدارة على الـ cloud.

### LangChain
framework لربط الموديلات بالأدوات والداتا وبناء agents.

### LlamaIndex
framework تركيزه على ربط الداتا بالـ LLMs وفهرستها.

### Function Calling
الموديل يطلّع اسم function و arguments منظمة، والتطبيق هو اللي ينفذها.

### Tool Calling
المفهوم الأعم لاستخدام أدوات، ومصطلح function calling بيتستخدم كتير بنفس المعنى.

### AI Agents
نظام يختار خطوات وأدوات ويتابع النتائج لحد ما يحقق هدف.

### Agentic Workflows
خطوات فيها LLM بيتخذ قرارات، بدرجات مختلفة من الاستقلالية.

### MCP
Model Context Protocol: بروتوكول مفتوح لربط تطبيقات AI بالأدوات ومصادر الداتا.

### Memory Systems
تخزين واسترجاع معلومات عبر الخطوات أو المحادثات.

### Planning
تقسيم الهدف لخطوات وترتيبها وتعديلها.

### ReAct
أسلوب بيبدّل بين reasoning و action و observation.

### Multi-Agent Systems
كذا agent بيتعاونوا أو يتنافسوا، بتكلفة وتعقيد أعلى.

### Guardrails
ضوابط على الـ input والـ output والأفعال لتقليل المخاطر، ومش ضمان كامل.

## K. Model Optimization and Deployment

### Quantization
تمثيل الأوزان أو الـ activations بدقة أقل لتقليل الذاكرة، وأحياناً تسريع الـ inference.

### Pruning
حذف أوزان أو أجزاء قليلة الأهمية.

### Distillation
هنا بيتستخدم لإنتاج موديل أصغر وأرخص في التشغيل (شوف قسم I).

### INT8 / INT4
تمثيل بأعداد صحيحة 8-bit أو 4-bit.

### GGUF
صيغة ملف لتخزين الموديل والـ metadata، مشهورة مع llama.cpp.

### GPTQ
طريقة post-training quantization بتقلل خطأ كل طبقة باستخدام معلومات من المرتبة التانية.

### AWQ
Activation-aware Weight Quantization: بتحمي الأوزان المهمة حسب إحصائيات الـ activations.

### Ollama
أداة سهلة لتحميل وتشغيل الموديلات محلياً.

### llama.cpp
محرك C/C++ لتشغيل LLMs على CPU و GPU.

### vLLM
محرك serving عالي الـ throughput، مشهور بـ PagedAttention.

### TensorRT-LLM
مكتبة من NVIDIA لتحسين inference الـ LLMs على GPUs بتاعتها.

### ONNX
صيغة مفتوحة لتبادل الموديلات بين frameworks و runtimes.

### Model Serving
إتاحة الموديل كخدمة تستقبل requests.

### Inference Engine
البرنامج اللي بينفذ حسابات الموديل بكفاءة.

### Throughput
كمية الشغل في الثانية، زي tokens/sec.

### Latency
زمن الرد. في الـ LLMs بنقيس كمان زمن أول token.

### Batching
معالجة كذا request مع بعض.

### Continuous Batching
إدخال وإخراج requests من الـ batch بين خطوات التوليد من غير انتظار الكل يخلص.

### GPU VRAM
ذاكرة الـ GPU اللي بتشيل الأوزان والـ KV cache والحسابات المؤقتة.

### CUDA
منصة NVIDIA لبرمجة الـ GPU.

### GPU Utilization
نسبة انشغال الـ GPU. الرقم العالي لوحده مش معناه كفاءة.

### Model Parallelism
تقسيم الموديل نفسه على كذا جهاز.

## L. AI Evaluation and Research

### Benchmark
مجموعة مهام وطريقة قياس موحدة للمقارنة.

### Evaluation Metrics
المقاييس الرقمية للأداء.

### Accuracy
نسبة التوقعات الصح من الإجمالي. ممكن تضلل مع الفئات غير المتوازنة.

### Precision / Recall / F1
`Precision = TP/(TP+FP)`، `Recall = TP/(TP+FN)`، و F1 المتوسط التوافقي بينهم.

### Perplexity
`exp(متوسط cross-entropy لكل token)`. أقل أحسن، والمقارنة لازم تبقى بنفس الداتا والـ tokenizer.

### BLEU / ROUGE
مقاييس تداخل النص مع مرجع: BLEU مشهور في الترجمة و ROUGE في التلخيص.

### MMLU
benchmark أسئلة اختيار من متعدد في 57 مادة.

### Human Evaluation
تقييم بشر للجودة بمعايير واضحة.

### LLM-as-a-Judge
موديل بيقيّم الردود. سريع لكن ممكن يبقى منحاز.

### SWE-bench
تقييم على حل issues حقيقية من مستودعات GitHub.

### Robustness
ثبات الأداء مع الـ noise وتغير الـ input أو التوزيع.

### Red Teaming
محاولة منظمة لإيجاد نقاط الضعف والسلوك الضار.

### Adversarial Testing
اختبار بمدخلات مصممة تخلي النظام يغلط.

### Safety Evaluation
قياس المخاطر والسلوك الضار قبل وبعد النشر.

### Ablation Study
شيل أو غيّر جزء وقيس الأثر علشان تعرف مساهمته.

### Reproducibility
قدرة الآخرين يوصلوا لنتائج مشابهة بنفس الطريقة (code و داتا و seeds وإعدادات).

### Research Papers
وثائق بتعرض سؤال وطريقة ونتائج. وجود paper على arXiv مش معناه إنه متراجع peer review.

### State of the Art (SOTA)
أفضل نتيجة معروفة على مهمة أو benchmark في وقت معين.
