# **🎨 NeuroFont**

**Deep Learning based Few-shot Vector Font Generator**  
An AI framework that generates 11,172 complete, professional-grade vector glyphs from just a few 'Seed' glyphs designed by a human.

## **📖 Introduction**

**NeuroFont** is an **AI-based font production automation project** that takes a **small set (approx. 20\) of Master Glyphs** designed by a font designer and automatically generates all remaining Korean character combinations (11,172 glyphs).

Traditional font design requires arduous repetitive labor to draw thousands of characters manually. NeuroFont addresses this inefficiency by combining **Implicit Neural Representation (INR)** and **Differentiable Vector Graphics (DiffVG)** technologies.

Our model perfectly learns the **Geometric Features**—such as subtle curvatures, stroke width variations, and serif shapes—from the input design drafts. It then creates the remaining characters in high-quality **Vector Graphics (SVG/TTF)** formats, free from resolution constraints. This goes beyond simple style mimicry, aiming for the production of **professional Typefaces** comparable to commercial fonts.

Currently, our primary goal is the generation of **Korean (Hangul)**, where the benefits of automation are greatest due to its massive character set (11,172 glyphs) and the developer's deep understanding of its structure. We plan to expand support to multiple languages, including English and Chinese, in the future.

## **✨ Key Features**

* **Design Assistant:** Designers only need to craft about 20 Master Glyphs (containing key component features like '가', '깋', '낗', '닣'), and the AI handles the remaining 99% of the work.  
* **Infinite Resolution with INR:** Utilizing function-based $f(x,y)$ neural representations instead of pixels, generating crisp curves that never pixelate, even at 4K/8K resolutions.  
* **Sharp Edges with MSDF:** Adopting **MSDF (Multi-channel Signed Distance Field)** instead of standard SDF to perfectly preserve 'Sharp Corners', which are critical for Sans-serif and Serif typefaces.  
* **Optimization-based Vectorization:** Following deep learning inference, a test-time optimization process using **DiffVG (Differentiable Renderer)** solves issues with varying stroke counts and topology, extracting editable Clean Vectors.

## **🏗️ Architecture**

NeuroFont adopts a **Two-Stage Hybrid Pipeline** to ensure the highest vector quality.

### **Stage 1: High-Fidelity SDF Generation**

Extracts the geometric style of the input drafts to generate high-resolution MSDF maps for all target characters.

* **Encoder:** **Vision Transformer (ViT)** effectively extracts the Global Structure (proportions, center of gravity) and Local Details (stroke endings, corners) of the input typeface images.  
* **Decoder:** **Style-Modulated SIREN**. Uses periodic activation functions (Sine) and FiLM layers to precisely restore the smooth curves and refined styles unique to design fonts.

### **Stage 2: Optimization-based Vectorization**

Uses the generated MSDF images as Ground Truth to optimize vector paths.

* **Method:** Test-time Optimization using **DiffVG**.  
* **Process:** Initializes multiple Bezier paths (Redundant Paths), then learns Control Points and Opacity to minimize the difference between the rendered result and the MSDF. Unnecessary paths are automatically removed via opacity masking.

## **✅ Roadmap & TODOs**

This project is currently in the early research and development stage. We plan to proceed according to the following milestones:

### **Data & Preprocessing**

* [ ] Build TTF to MSDF dataset conversion pipeline (using msdfgen)  
* [ ] Implement Korean component (Jamo) decomposition and embedding logic  
* [ ] Acquire commercial-grade font datasets for training (Google Fonts, OFL licensed fonts, etc.)

### **Model Development (Stage 1\)**

* [ ] Implement basic architecture for ViT Encoder \+ SIREN Decoder  
* [ ] Overfitting Test (Verify model convergence with a single character like 'ㅁ')  
* [ ] Design and implement MSDF Loss Function  
* [ ] Train on full dataset and tune hyperparameters

### **Vectorization (Stage 2\)**

* [ ] Build DiffVG-based Differentiable Rasterizer pipeline  
* [ ] Implement Multi-stage Blurring Loss (Coarse-to-Fine) to solve initialization issues  
* [ ] Implement Topology-Free Vectorization via Opacity ($\\alpha$) Learning  
* [ ] Develop SVG / TTF file export module

### **Release & Expansion**

* [ ] Release Pre-trained Model Weights  
* [ ] Provide inference demo scripts  
* [ ] Test datasets and training for multi-language support (English, Chinese)

## **🤝 Contributing**

**NeuroFont** is currently a project conducted for personal learning and research purposes. **We are not accepting external contributions (Pull Requests) at this time** until the core architecture and direction are fully established. However, we welcome suggestions or bug reports via the **\[Issues\]** tab. We plan to update the contribution guidelines once the project stabilizes.

## **⚠️ Disclaimer**

This project is conducted for personal research and experimental purposes. Therefore, due to developer circumstances, technical difficulties, or changes in direction, **development may be suspended or the project may be archived at any time without prior notice.** We ask for your understanding in advance.

## **📜 License**

MIT License
