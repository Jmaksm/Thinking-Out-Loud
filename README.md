# Thinking Out Loud · An interactive guide to Brain2Speech-Net

This self-contained educational site turns the supplied Brain2Speech-Net research figure into an interactive map. Click a component in the diagram or select one of the 12 walkthrough steps. It also includes the 49 sources from the earlier project and the Brain2Speech-Net preprint, grouped by topic.

## Open or publish

Open `index.html` in a browser. It runs locally without an account, API key, or build process. The research library is linked in the site navigation and at the same URL followed by `#resources`. The 52-source topic-colored timeline is accessible at `#timeline`; it includes the two related studies that are not in the original library. Undated resources are shown separately.

## What this educational demo does

The diagram and paper descriptions refer to Brain2Speech-Net (Chandra et al., 2026): https://arxiv.org/abs/2609.04455. Their preprint uses a learned GRU-based content encoder, CTC supervision, a deep-HMM, posterior pooling, and a VITS-based synthesizer. It decodes to speech without producing an intermediate text transcript at inference.

The interactive activities are **not** the authors' model or weights. They use artificial four-dimensional features, two short example phrases, a fixed distance classifier, simple smoothing, hand-set prototypes, and a much smaller HMM. They contain actual CTC forward sequence scoring and exact left-to-right forward–backward posterior calculation for this tiny example. All probabilities and numerical results in the activities are toy values, not clinical measurements. The count and duration controls are manually set, not learned predictors. The toy teacher and representations are not VITS outputs.

The waveform button plays a generated sine tone. The browser-voice button speaks the example text supplied by the visitor; neither audio example is output from neural data. The site does not record brain activity, audio, or other user information.

The page includes eight linked related studies with their reported WER, evaluation context, and publication year. These heterogeneous metrics are not a direct ranking.

The paper reports offline evaluation on prompted attempted-speech data from one participant, using synthetic pseudo-speech targets. Its real-time factor describes measured throughput under the paper's evaluation conditions, and does not by itself establish streaming or conversational latency. The site links the source for full methods and limitations.

## Attribution

The architecture figure was supplied by the user and is attributed to the cited preprint. The user-provided transparent version is embedded directly; the ambient background adapts to the viewport and respects reduced-motion settings. The educational software was created with gen AI assistance for Julia's NeuroAI project. Links to the original research papers, reviews, datasets and code are provided within the site.

## The _why_ and the _how_

I created this web app to explore how neuroscience and AI can work together to help restore communication through neural decoding. Drawing on my research, I turned the Brain2Speech-Net architecture into an interactive guide with simplified simulations of its key components for an inquisitive learner to play with it ang engage in sequential stages of the framework with the ease of finding supporting literature of interest!
