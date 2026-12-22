# World Models

[← All topics](../README.md)

A batsman facing a 160 km/h ball starts the swing before they can see where the ball will end up: they act on a prediction.

## Definition
Given the current state $s_t$ and an action $a_t$ taken at time $t$, *what happens next?*

$$
p(s_{t+1} \mid s_t, a_t)
$$

In practice a single observation rarely tells you the full state (a camera image doesn't show velocities or occluded objects), so models also carry a memory of the past, $h_t$, and predict $p(s_{t+1} \mid s_t, a_t, h_t)$.

### Let's look at standard Video Diffusion Models:

A text-conditioned video diffusion model is trained to denoise future frames given past frames and a prompt:

$$
\mathcal{L}(\theta) = \mathbb{E}\Big[\big\lVert \epsilon_\theta\big(x_{t+1:t+H}^{\tau},\ \tau,\ x_{\le t},\ c\big) - \epsilon \big\rVert^2\Big]
\quad\Longrightarrow\quad
p_\theta(x_{t+1:t+H} \mid x_{\le t},\ c)
$$

where $x_{\le t}$ is every frame so far, $x_{t+1:t+H}^{\tau}$ is the next $H$ frames with noise $\epsilon$ of level $\tau$ added, $\epsilon_\theta$ is the network that predicts that noise, and $c$ is the text prompt.

**Is this a world model?**

### What counts as a World Model

A strict test would have three parts:

- **It is action-conditioned.** _A text conditioned video diffusion model takes a prompt once but then gives you no control signal. **It is a video generator, not a world model.**_

- **It gets interventions right, not just correlations.** _Models can be perfect in distribution and improve with scale on new combinations of known attributes, but fail out of distribution. Accurate prediction on the training distribution is evidence of accurate prediction, not of a world model._

- **It stays coherent in closed loop.** _A world model's prediction at $t+1$ serves as its input at $t+2$, so errors are likely to compound. Most video models degrade within seconds._

### Policy vs World Model

![Policy versus world model](../assets/diagrams/week-08-policy-vs-world-model.svg)

A VLM-based policy is trained on static images and text, so it is largely blind to physical causality and temporal dynamics; it has to learn them from expensive robot data.

A world model is trained precisely on *consequences*. Once you can predict the consequences of an action sequence, you can **try $N$ plans in imagination and execute only the best one** in the real world.


### Two ways to use a world model

Whatever it predicts, a world model only helps if it changes decisions. There are two classic ways to use one.

**1. Plan with it** 

![Planning with a world model: CEM-based MPC](../assets/diagrams/week-08-mpc-cem.svg)

1. **Sample** $N$ action sequences $a_{t:t+H}$ from a Gaussian, where $a_{t:t+H}$ is the actions from now ($t$) to $H$ steps ahead and $H$ is the planning horizon.
2. **Roll out** each sequence through the world model.
3. **Score** each predicted future with a cost: distance to a goal image, or a success classifier.
4. **Refit** the Gaussian to the top-$k$ sequences and repeat (the **Cross-Entropy Method**, CEM — gradient-free).
5. **Execute** only the first action(s) of the best sequence, observe the real world, and **replan**.

Replanning every step is what makes an imperfect model usable: model error can only accumulate over the short window before the next real observation. The cost is search: the number of possible action sequences grows exponentially with $H$. Visual Foresight's pixel predictions were also **blurry**, because an L2 loss averages the possible futures (the same mode-averaging problem as week 3's MSE policy). The JEPA world models in Part 4 all plan this way.

**2. Train a policy inside it** Use the world model as a learned simulator, and train a policy on rollouts that never touch the real environment. Everything in Part 1 works this way.

![Latent imagination: encode once, then roll out in latent space](../assets/diagrams/week-08-latent-imagination.svg)

## World action models

In both uses above, the world model and the policy are separate. The action comes from *outside* the model (a planner, an RL actor), and the model only simulates its consequences. A **world action model (WAM)** merges the two: one model, given the state and a task, predicts the action *and* its consequence.

![Action-conditioned world model versus world action model](../assets/diagrams/week-08-acwm-vs-wam.svg)

**Action-conditioned world model (AC-WM).** The action is an *input*, chosen by an external policy $\pi$:

$$
a_t \sim \pi(a_t \mid s_t, g), \qquad s_{t+1} \sim p_\theta(s_{t+1} \mid s_t, a_t)
$$

**World action model (WAM).** The action is an *output*. Given the state and a goal $g$ (a text prompt or a goal state), one model predicts both:

$$
(a_t,\ s_{t+1}) \sim p_\theta(a_t,\ s_{t+1} \mid s_t,\ g)
= \underbrace{p_\theta(a_t \mid s_t, g)}_{\text{policy}}\ \underbrace{p_\theta(s_{t+1} \mid s_t, a_t, g)}_{\text{world model}}
$$

### Video Models -> WAMs

A video generation model, trained on huge amounts of internet video with no action labels, has already learned how scenes evolve. When we add a small action head to it, and fine-tune on robot data, the video backbone keeps predicting future frames; the new head learns to read actions from the backbone's features. 


![From a video model to a WAM: pretrain on video, then add a small action head](../assets/diagrams/week-08-video-to-wam.svg)



Compare this with a VLA, which inherits *semantics* from image–text pretraining but has to learn **dynamics and control** from teleoperation data alone. The WAM bet is that most of the knowledge a robot needs is in passive video, and only a thin slice of action-labelled data is needed on top.


## Generative world models

### Predicting pixels: DIAMOND

[*Diffusion for World Modeling: Visual Details Matter in Atari*](https://arxiv.org/abs/2405.12399) trains a denoiser to recover the clean next frame from a noised one:

$$
\mathcal{L}(\theta) = \mathbb{E}\Big[\big\lVert D_\theta\big(x_{t+1}^{\tau},\ \tau,\ x_{t-3:t},\ a_{t-3:t}\big) - x_{t+1} \big\rVert^2\Big]
$$

where $x_{t+1}$ is the real next frame, $x_{t+1}^{\tau}$ is that frame with noise of level $\tau$ added, $x_{t-3:t}$ and $a_{t-3:t}$ are the last 4 frames and actions it conditions on, and $D_\theta$ is the denoiser network with weights $\theta$.

![DIAMOND architecture](../assets/diagrams/diamond.png)

- **Architecture:** a U-Net. The past frames are stacked as extra input channels; actions and the noise level enter through adaptive group normalisation.
- **Why it is stable:** it uses the **EDM** formulation rather than DDPM. EDM predicts the clean frame when noise dominates, which keeps autoregressive rollouts stable with only **3 denoising steps** per frame.
- **The agent:** separate reward and termination heads turn the model into a full environment; an actor-critic is trained entirely inside it.

**Results.**

**On Atari (100k steps only, about 2 hrs of real-time play)**, Diamond obtains a human normalised score of 1.46. (**1** means as good as the human player)

| Model | Score | In words |
| --- | ---: | --- |
| DIAMOND (pixel diffusion) | **1.46** | above human level on average; beats the human on 11 of 26 games |
| DreamerV3 (latent) | 1.10 | about human level |

**Why pixels won here.** Models that compress frames into a few discrete tokens (like IRIS) make small but decisive mistakes: bricks flicker in Breakout, enemies turn into rewards in Asterix. The agent trained inside them learns from those mistakes. DIAMOND's sharp frames avoid them.

**Beyond Atari.** Trained on 87 hours of recorded *Counter-Strike* gameplay, the same model runs as a playable game engine: you control it with keyboard and mouse, and it draws about 10 frames per second on one consumer GPU.

> **Takeaway.** DIAMOND showed that predicting raw pixels works once the loss is a diffusion loss rather than L2: the imagined frames are sharp enough that an agent trained only inside them reaches above-human Atari play from two hours of real experience, and it beat the latent models of its time precisely because it didn't lose small details. What it costs is compute at every imagined step: a full image has to be denoised for each frame of every rollout, so the price grows with resolution and horizon, and much of the effort goes into pixels the task never needed. What it hasn't shown is that this carries over to robots: everything is in games with small, low-resolution screens, where rendering everything is affordable.

### Predicting a latent

DIAMOND renders every pixel of every imagined frame. The alternative is to **compress** each observation $o_t$ into a small latent $z_t$, predict $z_{t+1}$ instead of $o_{t+1}$, and decode back to pixels only when you need to look.

**How the encoder is trained: the VAE (recap of week 6).** An encoder $q_\phi(z \mid o)$ outputs a mean $\mu$ and standard deviation $\sigma$; a latent is sampled as $z = \mu + \sigma \odot \epsilon$, with $\epsilon \sim \mathcal{N}(0, I)$ (the reparameterisation trick, so gradients flow through the sample); a decoder $p_\theta(o \mid z)$ rebuilds the image. The loss is the negative ELBO:

$$
\mathcal{L}_{\text{VAE}} = \underbrace{\mathbb{E}_{q_\phi(z \mid o)}\big[-\ln p_\theta(o \mid z)\big]}_{\text{reconstruction}} + \beta\, \underbrace{D_{\mathrm{KL}}\big(q_\phi(z \mid o)\ \Vert\ \mathcal{N}(0, I)\big)}_{\text{keep the latent space smooth}}
$$


### DreamerV3: a compact latent, shaped by reconstruction
[*Mastering Diverse Domains through World Models*](https://arxiv.org/abs/2301.04104) introduces a compact latent, shaped by reconstruction.

![DreamerV3: world model learning (left) and actor-critic learning in imagination (right)](../assets/diagrams/dreamerv3.png)

$$
\begin{aligned}
\text{deterministic memory:}\quad & h_t = f(h_{t-1}, z_{t-1}, a_{t-1}) \\
\text{posterior (training, sees } o_t\text{):}\quad & z_t \sim q(z_t \mid h_t, o_t) \\
\text{prior (imagination, no } o_t\text{):}\quad & \hat{z}_t \sim p(\hat{z}_t \mid h_t) \\
\text{heads:}\quad & \hat{o}_t \sim p(o_t \mid h_t, z_t), \quad \hat{r}_t \sim p(r_t \mid h_t, z_t)
\end{aligned}
$$

where:

- $h_t$ is the deterministic memory (a GRU hidden state), and $f$ is the recurrent update.
- $z_t$ is the stochastic latent. $q$ is the **posterior**: the encoder's belief about $z_t$ after seeing the real image $o_t$. It plays the role of the VAE encoder.
- $p(\hat{z}_t \mid h_t)$ is the **prior**: the model's guess about $z_t$ from memory alone. It replaces the VAE's fixed $\mathcal{N}(0, I)$ with a learned prior that depends on the past.
- The heads decode a predicted image $\hat{o}_t$ and a predicted reward $\hat{r}_t$, where $r_t$ is the task reward at time $t$.

The world-model loss has the same shape as the VAE's, with the KL now taken against the learned prior:

$$
\mathcal{L}_{\text{RSSM}} = \mathbb{E}\Big[\underbrace{-\ln p(o_t \mid h_t, z_t)}_{\text{reconstruction}} \underbrace{- \ln p(r_t \mid h_t, z_t)}_{\text{reward}} + \beta\, D_{\mathrm{KL}}\big(q(z_t \mid h_t, o_t)\ \Vert\ p(z_t \mid h_t)\big)\Big]
$$


**Results.**

![DreamerV3 benchmark scores: one configuration against tuned expert algorithms](../assets/diagrams/dreamerv3-results.png)

DreamerV3 was the **first algorithm to reach the diamond with no human data**, learning purely by playing.

**On real robots:** [DayDreamer](https://arxiv.org/abs/2206.14176) (Wu et al., 2022) ran the same recipe on four real robots, with no simulator. A quadruped learned to walk from scratch in about **one hour** of real-world practice.

> **Takeaway.** DreamerV3 made learning inside a world model practical: imagining in a small latent instead of full frames makes it cheap enough to train on one GPU. However **the latent is shaped by reconstructing pixels**, so it holds whatever helps redraw the image whether or not the task needs it. What it lacks is scale: it learns one narrow environment at a time and has no way to absorb large amounts of existing video.

### Dreamer 4: rebuilding Dreamer from diffusion and transformers

![Dreamer 4: causal tokenizer (left) and interactive dynamics model (right)](../assets/diagrams/dreamer4.png)
In the order they are trained:

1. **Causal tokenizer**: A transformer encoder–decoder compresses each frame into a small set of continuous latent tokens. It is trained as a **masked autoencoder**.
2. **Dynamics model**: A ~1.6B-parameter transformer predicts the next frame's tokens $\hat{z}$ from past tokens and actions $a$. Attention is factorised: space-only attention within a frame in most layers, time attention across frames every 4th layer. Each action component (mouse, keyboard) becomes its own token. The KV cache plays the role of the RSSM's $h_t$.
3. **Shortcut forcing**, the new objective. Each frame's input $\tilde{z}$ comes with a noise level $\tau$ and a step size $d$ (the "t d" slider tokens in the figure). It combines two ideas:
   - *Diffusion forcing:* every frame in the sequence gets its **own noise level** $\tau_t$, so the model learns to denoise the next frame given a clean (or slightly noisy) past, exactly the situation of an autoregressive rollout.
   - *Shortcut models:* the network is also told the **step size** $d$ it should take, and is trained so that one big step matches two half-steps. At inference it generates each frame in just **4 denoising steps** instead of dozens.

   The network predicts the **clean latent** directly (x-prediction) rather than the velocity, which the authors found accumulates less error over long rollouts. The result runs in real time on a single GPU.
4. **Agent fine-tuning.** Task-conditioned *agent tokens* are inserted into the transformer, with small heads for the policy and reward trained by behaviour cloning. The agent tokens can read the world model's tokens, but the world model cannot read them, so the task cannot leak into the physics.
5. **Imagination RL.** The transformer is frozen; only the policy and value heads train, on rollouts imagined from dataset contexts. The policy objective, **PMPO**, uses only the *sign* of each advantage (good or bad), weights the positive and negative sets equally, and adds a KL penalty that keeps the policy close to the behaviour-cloned prior.

**Results.**

![Dreamer 4 offline diamond challenge: success rates per Minecraft item](../assets/diagrams/dreamer4-results.png)

- The gap opens on the **long** tasks. Copying humans (BC) almost never gets an iron pickaxe; practising in imagination lifts that to 29%. The difference between BC and Dreamer 4 is what the world model buys.
- Dreamer 4 is the first agent to get a diamond **purely from recorded data**, never touching the game. 0.7% is rare, but no other offline agent does it at all.

> **Takeaway.** Dreamer 4 is the strongest evidence so far that an agent can be trained entirely inside a learned world model and complete a long task (diamonds, about 20,000 actions) without ever touching the real environment, and that most of that model can be learned from recorded play without action labels. Imagination training is what made the difference on long tasks, far beyond copying humans or fine-tuning a VLA. The cost is enormous compute (hundreds of TPUs), well beyond most labs, and success on the hardest task is still rare (0.7%). It has also only been shown in one game; whether the same recipe holds for a real robot is open.

## Fast-WAM

### do WAMs need to imagine at test time?


![Fast-WAM training and inference](../assets/diagrams/week-08-fast-wam.svg)

**Architecture.** A Mixture-of-Transformers with two branches that share attention:

- a **video DiT**, initialised from the Wan2.2-5B video model (its text encoder and video VAE are reused too);
- an **action expert**, a smaller DiT of the same shape (~1B parameters), producing chunks of 32 actions.

Tokens come in three groups: clean latents of the current frame, noisy latents of the future frames (training only), and noisy action tokens. The attention mask is the key design: actions and future video can both look at the current frame, but **action tokens can never attend to future video tokens**. Whatever the action expert learns about the future, it has to learn through shared weights and attention to the present, not by copying the answer.

**Training.** Both branches are trained with flow matching (week 6):

$$
\mathcal{L} = \mathcal{L}_{\text{act}} + \lambda\, \mathcal{L}_{\text{vid}}, \qquad
\mathcal{L}_{\text{act}} = \mathbb{E}\big\lVert v_\theta(y^{\tau}, \tau) - (\epsilon - y) \big\rVert^2, \quad y^{\tau} = (1 - \tau)\,y + \tau\,\epsilon
$$

where $y$ is the clean target (the action chunk for $\mathcal{L}_{\text{act}}$; the future video latents for $\mathcal{L}_{\text{vid}}$, which has the same form), $\epsilon$ is Gaussian noise, $\tau \in [0, 1]$ is the noise level, $y^{\tau}$ is the noised target, $v_\theta$ is the network's predicted velocity, and $\lambda$ weights the video loss.

Ablations:

| Variant | Video at train time | Video at test time | LIBERO | RoboTwin 2.0 | Latency |
| --- | --- | --- | ---: | ---: | ---: |
| Fast-WAM-IDM (imagine, then act) | Yes | Generated first | 98.0% | 91.3% | 810 ms |
| Fast-WAM-Joint (denoise both together) | Yes | Generated jointly | 98.5% | 90.6% | — |
| **Fast-WAM** | Yes | **None** | 97.6% | **91.8%** | **190 ms** |
| Fast-WAM without video co-training | **No** | None | 93.5% | 83.8% | 190 ms |


>**Takeaway:** Predicting the future was valuable as a **training signal that shapes the representation**, not as a picture to plan with. That leads straight to the next question: if what we want is the representation, *do we need to predict pixels at all?*

## Building Intuition about Representation

A world model needs a compact description of what the camera sees, an **embedding** $z = f_\theta(x)$ produced by an encoder $f_\theta$ from an image $x$. We want to learn that encoder from raw images and video, without labels. Three ideas, each fixing the problem the previous one runs into, are enough to understand everything that follows.

### Idea 1: make two views of the same image agree

Take an image, make a second view of it (mask out some patches, crop it, change its colours), pass both through the same encoder, and train the encoder so the two embeddings are as **similar** as possible. The hope: to match a masked view to the full one, the encoder has to capture what the image actually contains.

![Maximising similarity between two views, and the trivial solution: collapse](../assets/diagrams/week-08-ssl-collapse.svg)

There is a trivial solution that causes a problem here, this is called **Representation Collapse**. If the encoder ignores its input and outputs the same constant vector for every image, the two embeddings are always identical and the loss is zero. The embedding then carries no information at all.

### Idea 2: also push different images apart (contrastive learning)

Keep pulling two views of the same image together (a **positive pair**), but also push embeddings of *different* images apart (a **negative pair**).

![Contrastive learning: positive pairs pulled together, negative pairs pushed apart](../assets/diagrams/week-08-ssl-contrastive.svg)

Collapse is now punished: if every image maps to the same vector, the negatives are identical too, and the loss is high.

**The problem: you need a lot of negatives.** The negatives only push the embedding apart in the directions they happen to cover. As the embedding gets bigger, there are more directions in which it can still partly collapse, and the number of negatives needed to rule them all out grows very quickly, roughly exponentially with the dimension (LeCun's argument in [*A Path Towards Autonomous Machine Intelligence*](https://openreview.net/pdf?id=BZ5a1r-kVsf), 2022). In practice that means huge batches, and you also have to decide what counts as "different": two photos of two different mugs are a negative pair, even if the task only cares that both are mugs.

### Idea 3: make every embedding dimension carry different information (redundancy reduction)

Instead of comparing *images* with each other, look at the *dimensions* of the embedding. [Barlow Twins](https://arxiv.org/abs/2103.03230) (Zbontar et al., 2021) passes two views of every image in a batch through twin encoders and computes the **cross-correlation matrix** $C$ between them: entry $C_{ij}$ measures how dimension $i$ of view A's embedding moves with dimension $j$ of view B's, across the batch.

![Redundancy reduction: push the cross-correlation matrix toward the identity](../assets/diagrams/week-08-ssl-redundancy.svg)

The target is the identity matrix:

$$
\mathcal{L}_{\text{BT}} = \underbrace{\sum_i \big(1 - C_{ii}\big)^2}_{\text{invariance}} + \lambda \underbrace{\sum_i \sum_{j \ne i} C_{ij}^2}_{\text{redundancy reduction}}
$$

- **Diagonal = 1 (invariance):** each dimension takes the same value for both views of an image. This is Idea 1 again.
- **Off-diagonal = 0 (redundancy reduction):** no two dimensions are correlated, so each one has to carry *different* information about the image.

## JEPA world models

### V-JEPA: learning from video by predicting hidden features

![V-JEPA: mask the video, encode what is left, predict the features of what was masked](../assets/diagrams/vjepa.png)

1. A video clip is cut into space-time patches (tokens). A **mask** hides large blocks of them, repeated across all frames, so the model can't just copy a patch from the next frame.
2. The **x-encoder** $E_\theta$ sees only the visible tokens.
3. The **predictor** $P_\phi$ gets the x-encoder's output plus placeholder "mask tokens" that mark where the hidden patches were, and predicts an embedding for each hidden patch.
4. The **y-encoder** $E_{\bar\theta}$ sees the *whole* clip; its embeddings of the hidden patches are the targets. The loss is the L1 distance between prediction and target.

**What stops collapse:** the y-encoder is not trained by gradients. Its weights are a slowly moving average (EMA) of the x-encoder's, and its output is under stop-gradient. The target therefore changes more slowly than the predictor can chase it, which in practice keeps the two from agreeing on a constant.

> **Takeaway.** V-JEPA showed that predicting in feature space, with no pixels, text or negatives, is enough to learn a strong general video encoder, and that it beats predicting pixels when everything else is held equal. But there are no actions yet: this is a representation, not a world model.

### V-JEPA 2: scale the encoder, then add actions

![V-JEPA 2: pretrain on internet video, then reuse the encoder for understanding, prediction and robot planning](../assets/diagrams/vjepa2.png)

[V-JEPA 2](https://arxiv.org/abs/2506.09985) (Assran et al., 2025) keeps V-JEPA's objective and scales everything, then reuses the frozen encoder for three things (right of the figure): answering questions about video (after aligning it with a language model), recognising and anticipating actions, and, with 62 hours of robot data, planning.

The pretraining data grows to over **1 million hours of internet video plus 1 million images**, and the encoder to a ViT-g with about 1 billion parameters.


**Results.** Deployed zero-shot on Franka arms in two labs it had never seen. Success over 10 trials per task, averaged over the two labs:

| Task | V-JEPA 2-AC | Octo (VLA) | In words |
| --- | ---: | ---: | --- |
| Reach | 100% | 100% | both can move the arm to a point |
| Grasp cup / box | 65% / 25% | 15% / 0% | picking up is much better, boxes are hard |
| Pick-and-place cup / box | 80% / 65% | 15% / 10% | best result, but see the caveat below |

A generative world model (NVIDIA's Cosmos) used with the same planner scored 0% on pick-and-place and took about 4 minutes per action instead of 16 seconds.


> **Takeaway.** V-JEPA 2 is the strongest evidence that a JEPA encoder scales like other foundation models: more video, a bigger model and longer training all help, and it leads on motion-heavy video understanding. V-JEPA 2-AC showed that a frozen JEPA encoder plus a small action-conditioned predictor trained on 62 hours of unlabelled robot video can plan real manipulation zero-shot, far cheaper than planning with a generative video model. What it doesn't show is long-horizon planning: the best results need a human to supply intermediate goal images, and 16 seconds per action is slow for a robot.

### V-JEPA 2.1: denser features

![V-JEPA 2.1 architecture: context loss on visible tokens, multi-level predictor, separate image and video tokenizers](../assets/diagrams/vjepa21.png)

[V-JEPA 2.1](https://arxiv.org/abs/2603.14482) (Mur-Labadia et al., 2026) fixes V-JEPA 2's main weakness. Its features were good at saying **what** is happening in a clip (global tasks) but spatially fragmented, poor at saying **where** things are (dense tasks such as depth and segmentation). Three changes, all visible in the figure:

- **Context loss (blue, bottom right):** the standard JEPA loss only supervises the *masked* tokens. 2.1 adds a second loss on the *visible* tokens too, weighted by how close each one is to a masked region, so every patch's feature must be meaningful.
- **Multi-level prediction:** the loss is applied at several intermediate layers of the encoder, not only the last.
- **Separate image and video inputs:** images and videos get their own patch embeddings (2D and 3D convolutions) plus a modality token, instead of treating an image as a frozen one-frame video.

**Results.**

![V-JEPA 2.1 vs V-JEPA 2 and the previous best frozen encoder, on dense and global tasks](../assets/diagrams/vjepa21-results.png)


> **Takeaway.** V-JEPA 2.1 shows that for control, *where* matters as much as *what*: making every patch feature meaningful improved depth and segmentation dramatically and translated directly into better robot grasping, without hurting recognition. It is a fix to the representation, not to planning, so the long-horizon and sub-goal limits of V-JEPA 2-AC still apply.

### LeWorldModel: end-to-end from pixels

V-JEPA 2-AC and DINO-WM both avoid collapse by **freezing** an encoder someone else trained. [LeWorldModel](https://arxiv.org/abs/2603.19312) (LeWM; Maes, Le Lidec, Scieur, LeCun & Balestriero, 2026) trains the encoder and predictor **together, from raw pixels**, with no EMA, no stop-gradient and no pretrained encoder:

- **Encoder:** a ViT-Tiny (~5M parameters). The embedding is the **CLS token**, through a small projector with batch normalisation.
- **Predictor:** a ~10M-parameter transformer with a causal mask over past frames; actions enter through adaptive LayerNorm.
- **Loss:** two terms only.

$$
\mathcal{L} = \big\lVert \hat{z}_{t+1} - z_{t+1} \big\rVert^2 + \lambda\, \mathrm{SIGReg}(Z), \qquad
\mathrm{SIGReg}(Z) = \frac{1}{M} \sum_{m=1}^{M} T\big(Z u_m\big)
$$

where $z_{t+1}$ is the encoder's embedding of the real next frame (gradients flow into it; there is no stop-gradient), $Z$ is the batch of embeddings, $u_1, \ldots, u_M$ are $M$ random unit directions (1024 by default), $Z u_m$ is the batch projected onto one direction (a list of numbers), $T$ is the Epps–Pulley test statistic, which measures how far those numbers are from a standard normal distribution, and $\lambda$ (0.1 by default) is the only hyperparameter that matters.

Why this prevents collapse: a collapsed encoder puts every embedding at the same point, which is as far from a Gaussian as possible, so SIGReg punishes it. And by the Cramér–Wold theorem, if *every* 1-D projection of a distribution is Gaussian, the whole distribution is, so checking random projections is enough.

more about SIGReg: https://rezabyt.github.io/blogposts/sigreg-tutorial.html

Results:

- **Cheap:** ~15M parameters, trains on one GPU in a few hours. Planning (CEM with 300 samples) finishes in under a second, up to **48× faster than DINO-WM**, because it uses one token per frame instead of a patch grid (~200× fewer tokens).
- **Competitive:** better than DINO-WM on Push-T, slightly worse on OGBench-Cube, worse on Two-Room navigation, where the low-diversity data weakens SIGReg.
- **Physically meaningful latents:** linear probes recover the agent position and the block's position and angle, and teleporting an object causes a significant spike in prediction error ("surprise"), while a colour change does not.

### RoboJEPA: scaling the predictor

[*RoboJEPA: Scaling Robotic Latent World Models*](https://arxiv.org/abs/2610.10515) (Zholus et al., 2026) asks whether JEPA world models get predictably better with scale, as language models do. It keeps the V-JEPA 2.1 encoder **frozen** and scales only the action-conditioned predictor, from 22M to **8B parameters**, the largest JEPA predictor trained so far.

- **Data:** 23 public robot datasets, 12 robot types (single arms, dual arms, humanoids), about 15,000 hours of video, 6,700 of them with actions.
- **Model:** a transformer that predicts the next frame's features from past features, proprioception and actions, trained with plain L1 loss. Planning is CEM toward a single goal image, as in V-JEPA 2-AC.
- **Claims:** (1) prediction error follows a scaling law in compute; (2) planning success in simulation improves predictably with compute; (3) on a real robot, bigger models succeed more, and they solve "long-horizon" tasks from a single goal image.

![RoboJEPA: prediction error vs compute, simulated planning success, real-robot success by model size](../assets/diagrams/robojepa-results.png)

Real-robot numbers for the two largest models, against two VLAs:

| | Goal given as | Grasp | Lift | Pick-and-place |
| --- | --- | ---: | ---: | ---: |
| π0-FAST | text | 22% | 12% | 40% |
| π0.5 | text | 5% | 0% | **53%** |
| RoboJEPA-4B | image | 60% | 30% | 21% |
| RoboJEPA-8B | image | **67%** | **50%** | 27% |

#### Reading it critically

The headline is "JEPA world models scale predictably, and that shows up on robots". The evidence for the first half is solid; the evidence for the second is thin.

- **The scaling law is a law for the training loss.** What scales cleanly is the L1 error of predicting the frozen encoder's features, the same quantity the model is trained to minimise, and the fitted floor (the irreducible error, about 0.20) is already close to what the largest models reach. A better fit to the features is not the same as a better robot.
- **The downstream trend needed help.** On the simple simulated tasks, which saturate early, success tracks compute. On the harder ones it didn't: smaller models often beat larger ones until the authors changed the training recipe (10-step rollouts instead of 2) and re-ran only the final phase from existing checkpoints. "Success" on the push task means the object moved *toward* the target.
- **The real-robot curve is noisy and small.** 30 episodes per model and task, scored by hand. With 30 trials, each success rate has a standard error of up to about 9 points, and the curve isn't monotonic: the 2B model beats the 4B on lift and on pick-and-place. The best pick-and-place result is 27%.
- **"Long-horizon" is generous.** The planner looks 5 steps ahead and an episode is 20 steps. The goal image is staged: the robot runs a predefined motion and a person places the object in the grasp position before the goal is recorded.
- **The VLA comparison isn't like-for-like,** as the authors say themselves: text versus image goals, different training data and controllers. On the one task both are built for, pick-and-place, π0.5 is about twice as good.
- **It is expensive to run.** Planning samples 4,096 action sequences per CEM round across at least 16 GPUs, with the robot wired to a cluster, and still takes several seconds per step.

What it does contribute: open checkpoints up to 8B, a recipe for training one model across many robots and camera setups, and the observation that capabilities appear in order as compute grows (moving the arm, then holding an object, then avoiding obstacles, then pushing objects).

> **Takeaway.** RoboJEPA shows that a JEPA predictor can be scaled to billions of parameters on mixed robot data and that its prediction error falls smoothly with compute. It does not yet show that this produces a much better robot: the real-world gains are small, noisy and on short tasks with staged goals, and the planner, not the predictor, looks like the bottleneck. A bigger model looking 5 steps ahead is still looking 5 steps ahead.

### Hierarchical planning with latent world models (HWM)

If the planner is the bottleneck, fix the planner. [*Hierarchical Planning with Latent World Models*](https://arxiv.org/abs/2604.03208) (Zhang et al., CoRL 2026) keeps the world model and changes how it is searched.

**The problem it targets.** A flat planner (CEM toward the goal image) fails in two ways:

- **Non-greedy tasks.** In pick-and-place, the arm must first move *away* from the goal (down to the object, close the gripper) before it can move toward it. A planner that scores "how close is the end of my plan to the goal image" gets stuck taking shortcuts. This is why V-JEPA 2-AC needed hand-made sub-goals.
- **Long tasks.** Errors compound over long rollouts, and the number of action sequences to search grows exponentially with the horizon.

![HWM: a high-level world model proposes a subgoal, a low-level world model plans primitive actions to reach it](../assets/diagrams/hwm.png)

**How it works.**

1. **Two world models in the same embedding space.** The **low-level** model is an ordinary one (here, V-JEPA 2-AC's): it predicts the next embedding from one small action. The **high-level** model predicts several seconds ahead in one step.
2. **Macro-actions.** The high-level model doesn't take a long list of small actions; an **action encoder** compresses each chunk of primitive actions into a short "macro-action" vector (4 numbers on the Franka). That keeps the high-level search small.
3. **Plan top-down.** The high-level planner searches over a few macro-actions to reach the goal image. Its first predicted embedding becomes a **subgoal** for the low-level planner, which searches over primitive actions to reach it. Both replan after every step.

Nothing is trained per task: both models learn only to predict the next embedding, from the same ~130 hours of unlabelled robot video. The subgoals that V-JEPA 2-AC needed a human for now come from the high-level model.

**Results.**

![HWM against flat planning on three world models, and success against planning time](../assets/diagrams/hwm-results.png)


| Method | Pick-and-place cup | Pick-and-place box | Drawer |
| --- | ---: | ---: | ---: |
| V-JEPA 2-AC, flat planner | 0% | 0% | 30% |
| V-JEPA 2-AC + hierarchy (HWM) | **70%** | **60%** | **70%** |
| Octo (VLA, image goal) | 0% | 0% | 43% |
| π0.5-DROID (VLA, text goal) | 68% | 36% | — |


> **Takeaway.** HWM is the clearest evidence so far that the main obstacle for JEPA world models on robots was the planner, not the representation: the same V-JEPA 2-AC model that scored 0% on pick-and-place from a single goal image reaches 70% once it plans in two levels, and planning gets faster. Every method still gets worse as tasks get longer, the high-level subgoals lose fine detail (most failures are near-misses and depth errors), and the evaluation is small (50 real trials per task). But it moves latent planning past the point where a human had to hand it the sub-goals.


[← Sequence Modeling](week-07-sequence-modeling.md) · [Next: Generalist Policies →](week-09-generalist-policies.md)
