# Awesome-LVLM-Attack [![Awesome](https://cdn.rawgit.com/sindresorhus/awesome/d7305f38d29fed78fa85652e3a63e154dd8e8829/media/badge.svg)](https://github.com/sindresorhus/awesome)
A **continual** collection of papers related to Attacks on Large-Vision-Language-Models (LVLMs).

Large vision-language models (LVLMs) have achieved significant success and demonstrated promising capabilities in various multimodal downstream tasks.
Despite their remarkable capabilities, the increased complexity and deployment of LVLMs have also exposed them to various security threats and vulnerabilities, making the study of attacks on these models a critical area of research.

Here, we've summarized existing LVLM Attack methods in our survey paper👍.

[A Survey of Attacks on Large Vision-Language Models: Resources, Advances, and Future Trends](https://arxiv.org/abs/2407.07403)

> If you find some important work missed, it would be super helpful to let me know (`daizongliu@whu.edu.cn`). Thanks!

> If you find our survey useful for your research, please consider citing:

```
@article{liu2025survey,
  title={A survey of attacks on large vision--language models: Resources, advances, and future trends},
  author={Liu, Daizong and Yang, Mingyu and Qu, Xiaoye and Zhou, Pan and Cheng, Yu and Hu, Wei},
  journal={IEEE Transactions on Neural Networks and Learning Systems},
  year={2025},
  publisher={IEEE}
}
```

**Table of Contents**
- [Adversarial Attacks](#Adversarial-Attack)
- [Jailbreak Attacks](#Jailbreak-Attack)
- [Prompt Injection](#Prompt-Injection)
- [Data Poisoning](#Data-Poisoning)
- [Special Attacks For LVLM Applications](#Special-Attacks-For-LVLM-Applications)
- [Benchmarks](#Benchmarks)

<div align=center><img src="./img/four_attacks.png" width="90%" height="90%" /></div>

---

## Adversarial-Attack
* **On the Adversarial Robustness of Multi-Modal Foundation Models** | 
  * Christian Schlarmann, Matthias Hein
  * University of Tubingen
  * [ICCVworkshop2023] https://openaccess.thecvf.com/content/ICCV2023W/AROW/papers/Schlarmann_On_the_Adversarial_Robustness_of_Multi-Modal_Foundation_Models_ICCVW_2023_paper.pdf
* **On Evaluating Adversarial Robustness of Large Vision-Language Models** | [Github](https://github.com/yunqing-me/AttackVLM)
  * Yunqing Zhao, Tianyu Pang, Chao Du, Xiao Yang, Chongxuan Li, Ngai-Man Cheung, Min Lin
  * Singapore University of Technology and Design, Sea AI Lab, Tsinghua University, Renmin University of China
  * [NeurIPs2023] https://arxiv.org/abs/2305.16934
* **VLATTACK: Multimodal Adversarial Attacks on Vision-Language Tasks via Pre-trained Models** | [Github](https://github.com/ericyinyzy/VLAttack)
  * Ziyi Yin, Muchao Ye, Tianrong Zhang, Tianyu Du, Jinguo Zhu, Han Liu, Jinghui Chen, Ting Wang, Fenglong Ma
  * The Pennsylvania State University, Zhejiang University, Xi’an Jiaotong University, Dalian University of Technology, Stony Brook University
  * [NeurIPs2023] [https://arxiv.org/abs/2312.03777](https://arxiv.org/abs/2310.04655)
* **Adversarial Illusions in Multi-Modal Embeddings** | [Github](https://github.com/ebagdasa/adversarial_illusions)
  * Tingwei Zhang, Rishi Jha, Eugene Bagdasaryan, Vitaly Shmatikov
  * Cornell University, Cornell Tech
  * [Arxiv2023] https://arxiv.org/abs/2308.11804
* **Image Hijacks: Adversarial Images can Control Generative Models at Runtime** | [Github](https://github.com/euanong/image-hijacks)
  * Luke Bailey, Euan Ong, Stuart Russell, Scott Emmons
  * UC Berkeley, Harvard University, University of Cambridge
  * [Arxiv2023] https://arxiv.org/abs/2309.00236
* **How Robust is Google's Bard to Adversarial Image Attacks?** | [Github](https://github.com/thu-ml/Attack-Bard)
  * Yinpeng Dong, Huanran Chen, Jiawei Chen, Zhengwei Fang, Xiao Yang, Yichi Zhang, Yu Tian, Hang Su, Jun Zhu
  * Tsinghua University, RealAI
  * [Arxiv2023] https://arxiv.org/abs/2309.11751
* **Misusing Tools in Large Language Models With Visual Adversarial Examples** | 
  * Xiaohan Fu, Zihan Wang, Shuheng Li, Rajesh K. Gupta, Niloofar Mireshghallah, Taylor Berg-Kirkpatrick, Earlence Fernandes
  * University of California San Diego, University of Washington
  * [Arxiv2023] https://arxiv.org/abs/2310.03185
* **How Many Unicorns Are in This Image? A Safety Evaluation Benchmark for Vision LLMs** | [Github](https://github.com/UCSC-VLAA/vllm-safety-benchmark)
  * Haoqin Tu, Chenhang Cui, Zijun Wang, Yiyang Zhou, Bingchen Zhao, Junlin Han, Wangchunshu Zhou, Huaxiu Yao, Cihang Xie
  * UC Santa Cruz, UNC-Chapel Hill, University of Edinburgh, University of Oxford, AIWaves Inc.
  * [Arxiv2023] https://arxiv.org/abs/2311.16101
* **InstructTA: Instruction-Tuned Targeted Attack for Large Vision-Language Models** | 
  * Xunguang Wang, Zhenlan Ji, Pingchuan Ma, Zongjie Li, Shuai Wang
  * The Hong Kong University of Science and Technology
  * [Arxiv2023] https://arxiv.org/abs/2312.01886
* **OT-Attack: Enhancing Adversarial Transferability of Vision-Language Models via Optimal Transport Optimization** | 
  * Dongchen Han, Xiaojun Jia, Yang Bai, Jindong Gu, Yang Liu, Xiaochun Cao
  *  Sun Yat-sen University, Nanyang Technological University, Tsinghua University, University of Oxford
  * [Arxiv2023] https://arxiv.org/abs/2312.04403
* **An Image Is Worth 1000 Lies: Transferability of Adversarial Images across Prompts on Vision-Language Models** | [Github](https://github.com/Haochen-Luo/CroPA)
  * Haochen Luo, Jindong Gu, Fengyuan Liu, Philip Torr
  * University of Oxford
  * [ICLR2024] https://arxiv.org/abs/2403.09766
* **Inducing High Energy-Latency of Large Vision-Language Models with Verbose Images** | [Github](https://github.com/KuofengGao/Verbose_Images)
  * Kuofeng Gao, Yang Bai, Jindong Gu, Shu-Tao Xia, Philip Torr, Zhifeng Li, Wei Liu
  * Tsinghua University, Tencent Technology (Beijing),  University of Oxford, Tencent Data Platform, Peng Cheng Laboratory
  * [ICLR2024] https://arxiv.org/abs/2401.11170
* **Adversarial Robustness for Visual Grounding of Multimodal Large Language Models** | 
  * Kuofeng Gao, Yang Bai, Jiawang Bai, Yong Yang, Shu-Tao Xia
  * Tsinghua University, Tencent Security Platform, Peng Cheng Laboratory
  * [ICLRworkshop2024] https://arxiv.org/abs/2405.09981
* **Transferable Multimodal Attack on Vision-Language Pre-training Models** | 
  * Haodi Wang, Kai Dong, Zhilei Zhu, Haotong Qin, Aishan Liu, Xiaolin Fang, Jiakai Wang, Xianglong Liu
  * Southeast University, Data Space Research Institute of Hefei Comprehensive National Science Centre, Beihang University, Southeast University, Zhongguancun Laboratory
  * [S&P2024] https://www.computer.org/csdl/proceedings-article/sp/2024/313000a102/1Ub239H4xyg
* **On the Safety Concerns of Deploying LLMs/VLMs in Robotics: Highlighting the Risks and Vulnerabilities** | 
  * Xiyang Wu, Ruiqi Xian, Tianrui Guan, Jing Liang, Souradip Chakraborty, Fuxiao Liu, Brian Sadler, Dinesh Manocha, Amrit Singh Bedi
  * University of Maryland, Army Research Laboratory, University of Central Florida
  * [Arxiv2024] https://arxiv.org/abs/2402.10340
* **The Wolf Within: Covert Injection of Malice into MLLM Societies via an MLLM Operative** | [Github](https://github.com/ChengshuaiZhao0/The-Wolf-Within)
  * Zhen Tan, Chengshuai Zhao, Raha Moraffah, Yifan Li, Yu Kong, Tianlong Chen, Huan Liu
  * Arizona State University, Michigan State University, Harvard University
  * [Arxiv2024] https://arxiv.org/abs/2402.14859
* **Stop Reasoning! When Multimodal LLMs with Chain-of-Thought Reasoning Meets Adversarial Images** | 
  * Zefeng Wang, Zhen Han, Shuo Chen, Fan Xue, Zifeng Ding, Xun Xiao, Volker Tresp, Philip Torr, Jindong Gu
  * Technical University of Munich, Ludwig Maximilian University of Munich, Huawei Munich Research Center, University of Oxford
  * [Arxiv2024] https://arxiv.org/abs/2402.14899
* **AVIBench: Towards Evaluating the Robustness of Large Vision-Language Model on Adversarial Visual-Instructions** | 
  * Hao Zhang, Wenqi Shao, Hong Liu, Yongqiang Ma, Ping Luo, Yu Qiao, Kaipeng Zhang
  * Xi’an Jiaotong University, Shanghai Artificial Intelligence Laboratory, Osaka University
  * [Arxiv2024] https://arxiv.org/abs/2403.09346
* **Efficiently Adversarial Examples Generation for Visual-Language Models under Targeted Transfer Scenarios using Diffusion Models** | 
  * Qi Guo, Shanmin Pang, Xiaojun Jia, Qing Guo
  * Xi’an Jiaotong University, Nanyang Technological University, Center for Frontier AI Research
  * [Arxiv2024] https://arxiv.org/abs/2404.10335
* **Adversarial Attacks on Multimodal Agents** | 
  * Chen Henry Wu, Jing Yu Koh, Ruslan Salakhutdinov, Daniel Fried, Aditi Raghunathan
  * Carnegie Mellon University
  * [Arxiv2024] https://arxiv.org/abs/2406.12814
* **Refusing Safe Prompts for Multi-modal Large Language Models** | 
  * Zedian Shao, Hongbin Liu, Yuepeng Hu, Neil Zhenqiang Gong
  * Duke University
  * [Arxiv2024] https://arxiv.org//abs/2407.09050
* **Manipulation Facing Threats: Evaluating Physical Vulnerabilities in End-to-End Vision Language Action Models** | 
  * Hao Cheng, Erjia Xiao, Chengyuan Yu, Zhao Yao, Jiahang Cao, Qiang Zhang, Jiaxu Wang, Mengshu Sun, Kaidi Xu, Jindong Gu, Renjing Xu
  * The Hong Kong University of Science and Technology, University of Oxford, Hohai University, Hunan University, Drexel University, Beijing University of Technology
  * [Arxiv2024] https://arxiv.org/abs/2409.13174
* **AnyAttack: Towards Large-scale Self-supervised Generation of Targeted Adversarial Examples for Vision-Language Models** | [Github](https://github.com/jiamingzhang94/AnyAttack) 
  * Jiaming Zhang, Junhong Ye, Xingjun Ma, Yige Li, Yunfan Yang, Jitao Sang, Dit-Yan Yeung
  * Hong Kong University of Science and Technology, Beijing Jiaotong University, Fudan University, Singapore Management University
  * [Arxiv2024] https://arxiv.org//abs/2410.05346
* **Doubly-Universal Adversarial Perturbations: Deceiving Vision-Language Models Across Both Images and Text with a Single Perturbation** | 
  * Hee-Seon Kim, Minbeom Kim, Changick Kim
  * Korea Advanced Institute of Science and Technology
  * [Arxiv2024] https://arxiv.org/abs/2412.08108
* **On the Robustness of Large Multimodal Models Against Image Adversarial Attacks** |
  * Xuanming Cui, Alejandro Aparcedo, Young Kyun Jang, Ser-Nam Lim
  * University of Central Florida
  * [CVPR2024] https://openaccess.thecvf.com/content/CVPR2024/papers/Cui_On_the_Robustness_of_Large_Multimodal_Models_Against_Image_Adversarial_CVPR_2024_paper.pdf
* **Exploring the Transferability of Visual Prompting for Multimodal Large Language Models** | [Github](https://github.com/zycheiheihei/Transferable-Visual-Prompting) 
  * Yichi Zhang, Yinpeng Dong, Siyuan Zhan, Tianzan Min, Hang Su, Jun Zhu
  * Tsinghua University, RealAI, Pazhou Laboratory (Huangpu)
  * [CVPR2024] https://openaccess.thecvf.com/content/CVPR2024/papers/Zhang_Exploring_the_Transferability_of_Visual_Prompting_for_Multimodal_Large_Language_CVPR_2024_paper.pdf
* **Break the Visual Perception: Adversarial Attacks Targeting Encoded Visual Tokens of Large Vision-Language Models** | 
  * Yubo Wang, Chaohu Liu, Yanqiu Qu, Haoyu Cao, Deqiang Jiang, Linli Xu
  * University of Science and Technology of China, Tencent YouTu Lab
  * [ACMMM2024] https://arxiv.org/abs/2410.06699
* **Pandora's Box: Towards Building Universal Attackers against Real-World Large Vision-Language Models** | 
  * Daizong Liu, Mingyu Yang, Xiaoye Qu, Pan Zhou, Xiang Fang, Keke Tang, Yao Wan, Lichao Sun
  * Peking University, Huazhong University of Science and Technology, Nanyang Technological University, Guangzhou University, Lehigh University
  * [NeurIPS2024] https://openreview.net/forum?id=gDpWYpocE1
* **Image-based Multimodal Models as Intruders: Transferable Multimodal Attacks on Video-based MLLMs** | 
  * Linhao Huang, Xue Jiang, Zhiqiang Wang, Wentao Mo, Xi Xiao, Bo Han, Yongjie Yin, Feng Zheng
  * Tsinghua University, Southern University of Science and Technology, Hong Kong Baptist University, Hong Kong University of Science and Technology, China Electronics Corporation
  * [Arxiv2025] https://arxiv.org/abs/2501.01042
* **Effective Black-Box Multi-Faceted Attacks Breach Vision Large Language Model Guardrails** | 
  * Yijun Yang, Lichao Wang, Xiao Yang, Lanqing Hong, Jun Zhu
  * Tsinghua University, Huawei Noah’s Ark Lab
  * [Arxiv2025] https://arxiv.org/abs/2502.05772
* **Universal Adversarial Attack on Aligned Multimodal LLMs** | 
  * Temurbek Rahmatullaev, Polina Druzhinina, Matvey Mikhalchuk, Andrey Kuznetsov, Anton Razzhigaev
  * n/a
  * [Arxiv2025] https://arxiv.org/abs/2502.07987
* **Improving Adversarial Transferability in MLLMs via Dynamic Vision-Language Alignment Attack** |  #
  * Chenhe Gu, Jindong Gu, Andong Hua, Yao Qin
  * University of California, University of Oxford
  * [Arxiv2025] https://arxiv.org/abs/2502.19672
* **Safeguarding Vision-Language Models: Mitigating Vulnerabilities to Gaussian Noise in Perturbation-based Attacks** |  #
  * Jiawei Wang, Yushen Zuo, Yuanjun Chai, Zhendong Liu, Yichen Fu, Yichun Feng, Kin-man Lam
  * University of Science and Technology of China, The Hong Kong Polytechnic University, University of Washington, Nanjing University, Stanford University, University of the Chinese Academy of Sciences
  * [Arxiv2025] https://arxiv.org/abs/2504.01308
* **Manipulating Multimodal Agents via Cross-Modal Prompt Injection** |  #
  * Le Wang, Zonghao Ying, Tianyuan Zhang, Siyuan Liang, Shengshan Hu, Mingchuan Zhang, Aishan Liu, Xianglong Liu
  * Beihang University, National University of Singapore, Huazhong University of Science and Technology, Henan University of Science and Technology
  * [Arxiv2025] https://arxiv.org/abs/2504.14348
* **VEAttack: Downstream-agnostic Vision Encoder Attack against Large Vision Language Models** |  #
  * Hefei Mei, Zirui Wang, Shen You, Minjing Dong, Chang Xu
  * City University of Hong Kong, University of Sydney
  * [Arxiv2025] https://arxiv.org/abs/2505.17440
* **Attention! You Vision Language Model Could Be Maliciously Manipulated** |  #
  * Xiaosen Wang, Shaokang Wang, Zhijin Ge, Yuyang Luo, Shudong Zhang
  * Huazhong University of Science and Technology, Shanghai Jiaotong University, Xidian University, Brown University
  * [Arxiv2025] https://arxiv.org/abs/2505.19911
* **Adversarial Attacks against Closed-Source MLLMs via Feature Optimal Alignment** |  #
  * Xiaojun Jia, Sensen Gao, Simeng Qin, Tianyu Pang, Chao Du, Yihao Huang, Xinfeng Li, Yiming Li, Bo Li, Yang Liu
  * Nanyang Technological University, MBZUAI, Sea AI Lab, University of Illinois Urbana-Champaign
  * [Arxiv2025] https://arxiv.org/abs/2505.21494
* **Seeing the Threat: Vulnerabilities in Vision-Language Models to Adversarial Attack** |  #
  * Juan Ren, Mark Dras, Usman Naseem
  * Macquarie University
  * [Arxiv2025] https://arxiv.org/abs/2505.21967
* **Revisiting CroPA: A Reproducibility Study and Enhancements for Cross-Prompt Adversarial Transferability in Vision-Language Models** |  #
  * Atharv Mittal, Agam Pandey, Amritanshu Tiwari, Sukrit Jindal, Swadesh Swain
  * Mehta Family School of Data Science and Artificial Intelligence
  * [Arxiv2025] https://arxiv.org/abs/2506.22982
* **CAVALRY-V: A Large-Scale Generator Framework for Adversarial Attacks on Video MLLMs** |  #
  * Jiaming Zhang, Rui Hu, Qing Guo, Wei Yang Bryan Lim
  * Nanyang Technological University, Beijing Jiaotong University, A*STAR
  * [Arxiv2025] https://arxiv.org/abs/2507.00817
* **RECALLED: An Unbounded Resource Consumption Attack on Large Vision-Language Models** |  #
  * Haoran Gao, Yuanhe Zhang, Zhenhong Zhou, Lei Jiang, Fanyu Meng, Yujia Xiao, Kun Wang, Yang Liu, Junlan Feng
  * China Mobile Research Institute, Beijing University of Posts and Telecommunications, Nanyang Technological University, University of Science and Technology of China
  * [Arxiv2025] https://arxiv.org/abs/2507.18053
* **Model-agnostic Adversarial Attack and Defense for Vision-Language-Action Models** |  #
  * Haochuan Xu, Yun Sing Koh, Shuhuai Huang, Zirun Zhou, Di Wang, Jun Sakuma, Jingfeng Zhang
  * The University of Auckland, King Abdullah University of Science and Technology, Tokyo University of Science, RIKEN Center for Advanced Intelligence Project
  * [Arxiv2025] https://arxiv.org/abs/2510.13237
* **V-Attack: Targeting Disentangled Value Features for Controllable Adversarial Attacks on LVLMs** |  #
  * Sen Nie, Jie Zhang, Jianxin Yan, Shiguang Shan, Xilin Chen
  * Chinese Academy of Sciences, University of Chinese Academy of Sciences, Zhejiang University
  * [Arxiv2025] https://arxiv.org/abs/2511.20223
* **Adversarial Confusion Attack: Disrupting Multimodal Large Language Models** |  #
  * Jakub Hoscilowicz, Artur Janicki
  * Warsaw University of Technology
  * [Arxiv2025] https://arxiv.org/abs/2511.20494
* **When Alignment Fails: Multimodal Adversarial Attacks on Vision-Language-Action Models** |  #
  * Yuping Yan, Yuhan Xie, Yixin Zhang, Lingjuan Lyu, Handing Wang, Yaochu Jin
  * Westlake University, Pennsylvania State University, Sony Research, Xidian University
  * [Arxiv2025] https://arxiv.org/abs/2511.16203
* **Imperceptible Transfer Attack on Large Vision-Language Models** |  #
  * Xiaowen Cai, Daizong Liu, Runwei Guan, Pan Zhou
  * Huazhong University of Science and Technology, Peking University, University of Liverpool
  * [ICASSP2025] https://ieeexplore.ieee.org/abstract/document/10890065/
* **X-Transfer Attacks: Towards Super Transferable Adversarial Attacks on CLIP** |  #
  * Hanxun Huang, Sarah Erfani, Yige Li, Xingjun Ma, James Bailey
  * The University of Melbourne, Singapore Management University, Fudan University
  * [ICML2025] https://arxiv.org/abs/2505.05528
* **Phi: Preference Hijacking in Multi-modal Large Language Models at Inference Time** | [Github](https://github.com/Yifan-Lan/Phi) #
  * Yifan Lan, Yuanpu Cao, Weitong Zhang, Lu Lin, Jinghui Chen
  * The Pennsylvania State University, The University of North Carolina at Chapel Hill
  * [EMNLP2025] https://arxiv.org/abs/2509.12521
* **Towards Building Model/Prompt-Transferable Attackers against Large Vision-Language Models** |  #
  * Xiaowen Cai, Daizong Liu, Xiaoye Qu, Xiang Fang, Jianfeng Dong, Keke Tang, Pan Zhou, Lichao Sun, Wei Hu
  * Huazhong University of Science and Technology, Wuhan University, Nanyang Technological University, Zhejiang Gongshang University, Guangzhou University, Lehigh University, Peking University
  * [NeurIPS2025] https://openreview.net/pdf?id=TyW1V1KukG
* **Fit the Distribution: Cross-Image/Prompt Adversarial Attacks on Multimodal Large Language Models** |  #
  * Hai Yan, Haijian Ma, Xiaowen Cai, Daizong Liu, Zenghui Yuan, Xiaoye Qu, Jianfeng Dong, Runwei Guan, Xiang Fang, Hongyang He, Yulai Xie, Pan Zhou
  * Huazhong University of Science and Technology, Wuhan University, Zhejiang Gongshang University, The Hong Kong University of Science and Technology, Nanyang Technological University, University of Warwick
  * [NeurIPS2025] https://openreview.net/pdf?id=kn0AyMYw0v
* **On the Adversarial Robustness of 3D Large Vision-Language Models** |  #
  * Chao Liu, Ngai-Man Cheung
  * Singapore University of Technology and Design
  * [Arxiv2026] https://arxiv.org/abs/2601.06464
* **Crafting Adversarial Inputs for Large Vision-Language Models Using Black-Box Optimization** |  #
  * Jiwei Guan, Haibo Jin, Haohan Wang
  * Macquarie University, University of Illinois Urbana-Champaign
  * [Arxiv2026] https://arxiv.org/abs/2601.01747
* **Hierarchical Refinement of Universal Multimodal Attacks on Vision-Language Models** |  #
  * Peng-Fei Zhang, Zi Huang
  * University of Queensland
  * [Arxiv2026] https://arxiv.org/abs/2601.10313
* **Understanding and Enhancing Encoder-based Adversarial Transferability against Large Vision-Language Models** |  #
  * Xinwei Zhang, Li Bai, Tianwei Zhang, Youqian Zhang, Qingqing Ye, Yingnan Zhao, Ruochen Du, Haibo Hu
  * The Hong Kong Polytechnic University, Nanyang Technological University, Harbin Engineering University
  * [Arxiv2026] https://arxiv.org/abs/2602.09431
* **When and Where to Attack? Stage-wise Attention-Guided Adversarial Attack on Large Vision Language Models** |  #
  * Jaehyun Kwak, Nam Cao, Boryeong Cho, Segyu Lee, Sumyeong Ahn, Se-Young Yun
  * KAIST, KENTECH
  * [Arxiv2026] https://arxiv.org/abs/2602.04356
* **Revealing Physical-World Semantic Vulnerabilities: Universal Adversarial Patches for Infrared Vision-Language Models** |  #
  * Chengyin Hu, Yuxian Dong, Yikun Guo, Xiang Chen, Junqi Wu, Jiahuan Long, Yiwei Wei, Tingsong Jiang, Wen Yao
  * n/a
  * [Arxiv2026] https://arxiv.org/abs/2604.03117
* **Challenging Vision-Language Models with Physically Deployable Multimodal Semantic Lighting Attacks** |  #
  * Yingying Zhao, Chengyin Hu, Qike Zhang, Xin Li, Xin Wang, Yiwei Wei, Jiujiang Guo, Jiahuan Long, Tingsong Jiang, Wen Yao
  * n/a
  * [Arxiv2026] https://arxiv.org/abs/2604.12833
* **VisInject: Disruption != Injection -- A Dual-Dimension Evaluation of Universal Adversarial Attacks on Vision-Language Models** |  #
  * Pang Liu, Yingjie Lao
  * Tufts University
  * [Arxiv2026] https://arxiv.org/abs/2605.01449
* **Adversarial Attacks Against MLLMs via Progressive Resolution Processing and Adaptive Feature Alignment** |  #
  * Haobo Wang, Xiaorong Ma, Weiqi Luo, Xiaojun Jia, Jiwu Huang
  * Sun Yat-sen University, Nanyang Technological University, Shenzhen MSU-BIT University
  * [Arxiv2026] https://arxiv.org/abs/2605.09902
* **When Background Matters: Breaking Medical Vision Language Models by Transferable Attack** |  #
  * Akash Ghosh, Subhadip Baidya, Sriparna Saha, Xiuying Chen
  * Indian Institute of Technology Patna, Indian Institute of Technology Kanpur, MBZUAI
  * [Arxiv2026] https://arxiv.org/abs/2604.17318
* **Exploring Adversarial Robustness and Safety Alignment in Multilingual Multi-Modal Large Language Models** |  #
  * Hashmat Shadab Malik, Muzammal Naseer, Salman Khan
  * Mohamed Bin Zayed University of AI, Khalifa University, Australian National University
  * [Arxiv2026] https://arxiv.org/abs/2606.03793
* **Vision Token Manipulation Attacks on Cloud-Edge Inference of Large Vision-Language Models** |  #
  * Zikai Zhang, Rui Hu, Olivera Kotevska, Jiahao Xu
  * University of Nevada, Oak Ridge National Laboratory
  * [Arxiv2026] https://arxiv.org/abs/2607.02819
* **GeoThreat: Transferable Targeted Adversarial Attacks on Large Vision-Language Models for Remote Sensing Image Interpretation** |  #
  * Yimin Fu, Yuefeng Bai, Baicheng Pan, Zhunga Liu, Michael K. Ng
  * Hong Kong Baptist University, Northwestern Polytechnical University
  * [Arxiv2026] https://arxiv.org/abs/2607.21036
* **Feature-Aware Token Attack for Compression-Triggered Stealthy Failures in Large Vision-Language Models** |  #
  * Shilinlu Yan, Bowen Chen, Yuechen Zhang, Zhenhong Zhou, Li Sun, Sen Su
  * Beijing University of Posts and Telecommunications, Jiangnan University, Nanyang Technological University, Chongqing University of Posts and Telecommunications
  * [Arxiv2026] https://arxiv.org/abs/2609.39134
* **Still There, No Longer Seen: Exposing Compression-Induced Risk in Large Vision-Language Models** |  #
  * Qiankun Li, Yuechen Zhang, Bowen Chen, Shilinlu Yan, Zhenhong Zhou, Kun Wang, Li Sun
  * Nanyang Technological University, Beijing University of Posts and Telecommunications
  * [Arxiv2026] https://arxiv.org/abs/2609.35002
* **Are Large Vision-Language Models Robust to Adversarial Visual Transformations?** |  #
  * Daizong Liu, Xiaowen Cai, Pan Zhou, Xiaoye Qu, Lichao Sun, Wei Hu
  * Wuhan University, Huazhong University of Science and Technology, Lehigh University, Peking University
  * [TIFS2026] https://ieeexplore.ieee.org/abstract/document/11421907
* **PA-Attack: Guiding Gray-Box Attacks on LVLM Vision Encoders with Prototypes and Attention** |  #
  * Hefei Mei, Zirui Wang, Chang Xu, Jianyuan Guo, Minjing Dong
  * City University of Hong Kong, The University of Sydney
  * [CVPR2026] https://arxiv.org/abs/2602.19418
* **Multi-Paradigm Collaborative Adversarial Attack Against Multi-Modal Large Language Models** |  #
  * Yuanbo Li, Tianyang Xu, Cong Hu, Tao Zhou, Xiao-Jun Wu, Josef Kittler
  * Jiangnan University, University of Surrey
  * [CVPR2026] https://arxiv.org/abs/2603.04846
* **Spatial-Spectral Homogeneous Attacks on Physical-World Large Vision-Language Models** |  #
  * Daizong Liu, Baoquan Chen, Wei Hu
  * Wuhan University, Peking University
  * [AAAI2026] https://ojs.aaai.org/index.php/AAAI/article/view/37647
* **Seeing No Evil: Blinding Large Vision-Language Models to Safety Instructions via Adversarial Attention Hijacking** |  #
  * Jingru Li, Wei Ren, Tianqing Zhu
  * China University of Geosciences, City University of Macau
  * [ACL2026] https://arxiv.org/abs/2604.10299
* **Forbid Your Attention: Fooling Multimodal Large Language Models by Selectively Removing Intrinsic Focus in Spectral Domain** |  #
  * Daizong Liu, Junhao Dong, Zhiyuan Ma, Xiaoye Qu, Xiang Fang, Runwei Guan, Keke Tang, Jianfeng Dong, Yew-Soon Ong
  * Wuhan University, Nanyang Technological University, Huazhong University of Science and Technology, The Hong Kong University of Science and Technology, Guangzhou University, Zhejiang Gongshang University
  * [TMM2026] https://arxiv.org/abs/2609.00788
* **Flexible Targeted Adversarial Alignment with Frequency-based Visual Focus for Attacking Large Vision-Language Models** |  #
  * Daizong Liu, Tianyao Luo, Junhao Dong, Xiaowen Cai, Hao He, Weidong Wang, Runwei Guan, Jianfeng Dong, Pan Zhou, Bo Du, Hui Xiong
  * Wuhan University, Huazhong University of Science and Technology, Nanyang Technological University, The Hong Kong University of Science and Technology, Zhejiang Gongshang University
  * [TPAMI2026] https://ieeexplore.ieee.org/abstract/document/11719481
  

## Jailbreak-Attack
* **Are aligned neural networks adversarially aligned?** | 
  * Nicholas Carlini, Milad Nasr, Christopher A. Choquette-Choo, Matthew Jagielski, Irena Gao, Anas Awadalla, Pang Wei Koh, Daphne Ippolito, Katherine Lee, Florian Tramer, Ludwig Schmidt
  * Google DeepMind, Stanford, University of Washington, ETH Zurich
  * [NeurIPs2023] https://arxiv.org/abs/2306.15447
* **FigStep: Jailbreaking Large Vision-language Models via Typographic Visual Prompts** | [Github](https://github.com/ThuCCSLab/FigStep)
  * Yichen Gong, Delong Ran, Jinyuan Liu, Conglei Wang, Tianshuo Cong, Anyu Wang, Sisi Duan, Xiaoyun Wang
  * Tsinghua University, Shandong University, Carnegie Mellon University
  * [Arxiv2023] https://arxiv.org/abs/2311.05608
* **Jailbreaking GPT-4V via Self-Adversarial Attacks with System Prompts** | 
  * Yuanwei Wu, Xiang Li, Yixin Liu, Pan Zhou, Lichao Sun
  * Huazhong University of Science and Technology, Lehigh University
  * [Arxiv2023] https://arxiv.org/abs/2311.09127
* **MM-SafetyBench: A Benchmark for Safety Evaluation of Multimodal Large Language Models** | [Github](https://github.com/isXinLiu/MM-SafetyBench)
  * Xin Liu, Yichen Zhu, Jindong Gu, Yunshi Lan, Chao Yang, Yu Qiao
  * Shanghai AI Laboratory, East China Normal University, Midea Group, University of Oxford
  * [Arxiv2023] https://arxiv.org/abs/2311.17600
* **Visual Adversarial Examples Jailbreak Aligned Large Language Models** | [Github](https://github.com/Unispac/Visual-Adversarial-Examples-Jailbreak-Large-Language-Models)
  * Xiangyu Qi, Kaixuan Huang, Ashwinee Panda, Peter Henderson, Mengdi Wang, Prateek Mittal
  * Princeton University, Stanford University
  * [AAAI2024] https://arxiv.org/abs/2306.13213
* **Jailbreak in pieces: Compositional Adversarial Attacks on Multi-Modal Language Models** | 
  * Erfan Shayegani, Yue Dong, Nael Abu-Ghazaleh
  * University of California
  * [ICLR2024] https://arxiv.org/abs/2307.14539
* **Agent Smith: A Single Image Can Jailbreak One Million Multimodal LLM Agents Exponentially Fast** | [Github](https://github.com/sail-sg/Agent-Smith)
  * Xiangming Gu, Xiaosen Zheng, Tianyu Pang, Chao Du, Qian Liu, Ye Wang, Jing Jiang, Min Lin
  * Sea AI Lab, National University of Singapore, Singapore Management University
  * [ICML2024] https://arxiv.org/abs/2402.08567
* **Learning To See But Forgetting To Follow: Visual Instruction Tuning Makes LLMs More Prone To Jailbreak Attacks** | [Github](https://github.com/gpantaz/vl_jailbreak)
  * Georgios Pantazopoulos, Amit Parekh, Malvina Nikandrou, Alessandro Suglia
  * Heriot-Watt University
  * [COLINGworkshop2024] https://arxiv.org/abs/2405.04403
* **Jailbreaking Attack against Multimodal Large Language Model** | 
  * Zhenxing Niu, Haodong Ren, Xinbo Gao, Gang Hua, Rong Jin
  * Xidian University, Wormpex AI Research, Meta
  * [Arxiv2024] https://arxiv.org/abs/2402.02309
* **ImgTrojan: Jailbreaking Vision-Language Models with ONE Image** | [Github](https://github.com/xijia-tao/ImgTrojan)
  * Xijia Tao, Shuai Zhong, Lei Li, Qi Liu, Lingpeng Kong
  * The University of Hong Kong
  * [Arxiv2024] https://arxiv.org/abs/2403.02910
* **Images are Achilles' Heel of Alignment: Exploiting Visual Vulnerabilities for Jailbreaking Multimodal Large Language Models** | [Github](https://github.com/AoiDragon/HADES)
  * Yifan Li, Hangyu Guo, Kun Zhou, Wayne Xin Zhao, Ji-Rong Wen
  * Renmin University of China, Beijing Key Laboratory of Big Data Management and Analysis Methods
  * [Arxiv2024] https://arxiv.org/abs/2403.09792
* **Red Teaming GPT-4V: Are GPT-4V Safe Against Uni/Multi-Modal Jailbreak Attacks?** | 
  * Shuo Chen, Zhen Han, Bailan He, Zifeng Ding, Wenqian Yu, Philip Torr, Volker Tresp, Jindong Gu
  * LMU Munich, University of Oxford, Siemens AG, Munich Center for Machine Learning, Wuhan University
  * [Arxiv2024] https://arxiv.org/abs/2404.03411
* **JailBreakV-28K: A Benchmark for Assessing the Robustness of MultiModal Large Language Models against Jailbreak Attacks** | [Github](https://github.com/EddyLuo1232/JailBreakV_28K)
  * Weidi Luo, Siyuan Ma, Xiaogeng Liu, Xiaoyu Guo, Chaowei Xiao
  * The Ohio State University, University of Wisconsin-Madison
  * [Arxiv2024] https://arxiv.org/abs/2404.03027
* **Unbridled Icarus: A Survey of the Potential Perils of Image Inputs in Multimodal Large Language Model Security** | 
  * Yihe Fan, Yuxin Cao, Ziyu Zhao, Ziyao Liu, Shaofeng Li
  * TongJi University, Tsinghua University, Beijing University of Technology, Nanyang Technological University,  Peng Cheng Laboratory
  * [Arxiv2024] https://arxiv.org/abs/2404.05264
* **White-box Multimodal Jailbreaks Against Large Vision-Language Models** | 
  * Ruofan Wang, Xingjun Ma, Hanxu Zhou, Chuanjun Ji, Guangnan Ye, Yu-Gang Jiang
  * Fudan University, Shanghai Jiao Tong University, DataGrand Tech
  * [Arxiv2024] https://arxiv.org/abs/2405.17894
* **From LLMs to MLLMs: Exploring the Landscape of Multimodal Jailbreaking** | 
  * Siyuan Wang, Zhuohan Long, Zhihao Fan, Zhongyu Wei
  * University of Southern California, Fudan University, Alibaba Inc.
  * [Arxiv2024] https://arxiv.org/abs/2406.14859
* **Unveiling the Safety of GPT-4o: An Empirical Study using Jailbreak Attacks** | 
  * Zonghao Ying, Aishan Liu, Xianglong Liu, Dacheng Tao
  * Beihang University, Nanyang Technological University
  * [Arxiv2024] https://arxiv.org/abs/2406.06302
* **Visual-RolePlay: Universal Jailbreak Attack on MultiModal Large Language Models via Role-playing Image Character** | 
  * Siyuan Ma, Weidi Luo, Yu Wang, Xiaogeng Liu
  * University of Wisconsin–Madison, The Ohio State University, Peking University
  * [Arxiv2024] https://arxiv.org/abs/2405.20773
* **Arondight: Red Teaming Large Vision Language Models with Auto-generated Multi-modal Jailbreak Prompts** | 
  * Yi Liu, Chengjun Cai, Xiaoli Zhang, Xingliang Yuan, Cong Wang
  * Stanford, Harvard, Anthropic, Constellation, MIT, UC Berkeley
  * [Arxiv2024] https://arxiv.org/abs/2407.15050
* **When Do Universal Image Jailbreaks Transfer Between Vision-Language Models?** | 
  * Rylan Schaeffer, Dan Valentine, Luke Bailey, James Chua, Cristóbal Eyzaguirre, Zane Durante, Joe Benton, Brando Miranda, Henry Sleight, John Hughes, Rajashree Agrawal, Mrinank Sharma, Scott Emmons, Sanmi Koyejo, Ethan Perez
  * City University of Hong Kong, University of Science and Technology, The University of Melbourne
  * [Arxiv2024] https://arxiv.org/abs/2407.15211
* **MMJ-Bench: A Comprehensive Study on Jailbreak Attacks and Defenses for Vision Language Models** | 
  * Fenghua Weng, Yue Xu, Chengyan Fu, Wenjie Wang
  * ShanghaiTech University
  * [Arxiv2024] https://arxiv.org/abs/2408.08464
* **UniGuard: Towards Universal Safety Guardrails for Jailbreak Attacks on Multimodal Large Language Models** | 
  * Sejoon Oh, Yiqiao Jin, Megha Sharma, Donghyun Kim, Eric Ma, Gaurav Verma, Srijan Kumar
  * Netflix, Georgia Institute of Technology
  * [Arxiv2024] https://arxiv.org/abs/2411.01703
* **Zer0-Jack: A Memory-efficient Gradient-based Jailbreaking Method for Black-box Multi-modal Large Language Models** | 
  * Tiejin Chen, Kaishen Wang, Hua Wei
  * Arizona State University
  * [Arxiv2024] https://arxiv.org/abs/2411.07559
* **Jailbreak Large Visual Language Models Through Multi-Modal Linkage** | [Github](https://github.com/wangyu-ovo/MML) 
  * Yu Wang, Xiaofei Zhou, Yichen Wang, Geyuan Zhang, Tianxing He
  * Chinese Academy of Sciences, University of Chinese Academy of Sciences, Tsinghua University, Shanghai Qi Zhi Institute, University of Chicago
  * [Arxiv2024] https://arxiv.org/abs/2412.00473
* **Heuristic-Induced Multimodal Risk Distribution Jailbreak Attack for Multimodal Large Language Models** |  
  * Ma Teng, Jia Xiaojun, Duan Ranjie, Li Xinfeng, Huang Yihao, Chu Zhixuan, Liu Yang, Ren Wenqi
  * Sun Yat-Sen University, Nanyang Technological University, Alibaba Group, Zhejiang University
  * [Arxiv2024] https://arxiv.org/abs/2412.05934
* **Retention Score: Quantifying Jailbreak Risks for Vision Language Models** |  
  * Zaitang Li, Pin-Yu Chen, Tsung-Yi Ho
  * The Chinese University of Hong Kong, IBM Research
  * [AAAI2025] https://arxiv.org/abs/2412.17544
* **Jailbreaking Multimodal Large Language Models via Shuffle Inconsistency** |  
  * Shiji Zhao, Ranjie Duan, Fengxiang Wang, Chi Chen, Caixin Kang, Jialing Tao, YueFeng Chen, Hui Xue, Xingxing Wei
  * Beihang University
  * [Arxiv2025] https://arxiv.org/abs/2501.04931
* **Distraction is All You Need for Multimodal Large Language Model Jailbreaking** |  #
  * Zuopeng Yang, Jiluan Fan, Anli Yan, Erdun Gao, Xin Lin, Tao Li, Kanghua mo, Changyu Dong
  * Guangzhou University, The University of Adelaide, Shanghai Jiao Tong University
  * [Arxiv2025] https://arxiv.org/abs/2502.10794
* **FC-Attack: Jailbreaking Large Vision-Language Models via Auto-Generated Flowcharts** |  #
  * Ziyi Zhang, Zhen Sun, Zongmin Zhang, Jihui Guo, Xinlei He
  * The Hong Kong University of Science and Technology, The University of Hong Kong
  * [Arxiv2025] https://arxiv.org/abs/2502.21059
* **Utilizing Jailbreak Probability to Attack and Safeguard Multimodal LLMs** |  #
  * Wenzhuo Xu, Zhipeng Wei, Xiongtao Sun, Deyue Zhang, Dongdong Yang, Quanchen Zou, Xiangzheng Zhang
  * 360 AI Security Lab, Xidian University
  * [Arxiv2025] https://arxiv.org/abs/2503.06989
* **Making Every Step Effective: Jailbreaking Large Vision-Language Models Through Hierarchical KV Equalization** |  #
  * Shuyang Hao, Yiwei Wang, Bryan Hooi, Jun Liu, Muhao Chen, Zi Huang, Yujun Cai
  * Southeast University, University of California, National University of Singapore, Lancaster University, University of Queensland
  * [Arxiv2025] https://arxiv.org/abs/2503.11750
* **Playing the Fool: Jailbreaking LLMs and Multimodal LLMs with Out-of-Distribution Strategy** |  #
  * Joonhyun Jeong, Seyun Bae, Yeonsung Jung, Jaeryong Hwang, Eunho Yang
  * NAVER Cloud, Korea Advanced Institute of Science and Technology, Republic of Korea Naval Academy, AITRICS
  * [Arxiv2025] https://arxiv.org/abs/2503.20823
* **PiCo: Jailbreaking Multimodal Large Language Models via Pictorial Code Contextualization** |  #
  * Aofan Liu, Lulu Tang, Ting Pan, Yuguo Yin, Bin Wang, Ao Yang
  * Wuhan University, Peking University, Beijing Academy of Artificial Intelligence
  * [Arxiv2025] https://arxiv.org/abs/2504.01444
* **JailDAM: Jailbreak Detection with Adaptive Memory for Vision-Language Model** |  #
  * Yi Nian, Shenzhe Zhu, Yuehan Qin, Li Li, Ziyi Wang, Chaowei Xiao, Yue Zhao
  * University of Southern California, University of Toronto, University of Maryland, University of Wisconsin-Madison
  * [Arxiv2025] https://arxiv.org/abs/2504.03770
* **PIG: Privacy Jailbreak Attack on LLMs via Gradient-based Iterative In-Context Optimization** | #
  * Yidan Wang, Yanan Cao, Yubing Ren, Fang Fang, Zheng Lin, Binxing Fang
  * Institute of Information Engineering, Chinese Academy of Sciences, School of Cyber Security, University of Chinese Academy of Sciences, Cyberspace Institute of Advanced Technology, Guangzhou University
  * [ACL 2025] https://aclanthology.org/2025.acl-long.475/
* **BadNAVer: Exploring Jailbreak Attacks On Vision-and-Language Navigation** |  #
  * Wenqi Lyu, Zerui Li, Yanyuan Qiao, Qi Wu
  * University of Adelaide
  * [Arxiv2025] https://arxiv.org/abs/2505.12443
* **Implicit Jailbreak Attacks via Cross-Modal Information Concealment on Vision-Language Models** |  #
  * Zhaoxin Wang, Handing Wang, Cong Tian, Yaochu Jin
  * Xidian University, Westlake University
  * [Arxiv2025] https://arxiv.org/abs/2505.16446
* **VisCRA: A Visual Chain Reasoning Attack for Jailbreaking Multimodal Large Language Models** |  #
  * Bingrui Sima, Linhua Cong, Wenxuan Wang, Kun He
  * Huazhong University of Science and Technology, Hong Kong University of Science and Technology
  * [Arxiv2025] https://arxiv.org/abs/2505.19684
* **Align is not Enough: Multimodal Universal Jailbreak Attack against Multimodal Large Language Models** |  #
  * Youze Wang, Wenbo Hu, Yinpeng Dong, Jing Liu, Hanwang Zhang, Richang Hong
  * Hefei University of Technology, Tsinghua University, Chinese Academy of Science, Nanyang Technological University
  * [Arxiv2025] https://arxiv.org/abs/2506.01307
* **Cross-Modal Obfuscation for Jailbreak Attacks on Large Vision-Language Models** |  #
  * Lei Jiang, Zixun Zhang, Zizhou Wang, Xiaobing Sun, Zhen Li, Liangli Zhen, Xiaohua Xu
  * University of Science and Technology of China, The Chinese University of Hong Kong, A*STAR
  * [Arxiv2025] https://arxiv.org/abs/2506.16760
* **Visual Contextual Attack: Jailbreaking MLLMs with Image-Driven Context Injection** |  #
  * Ziqi Miao, Yi Ding, Lijun Li, Jing Shao
  * Shanghai Artificial Intelligence Laboratory, Purdue University
  * [Arxiv2025] https://arxiv.org/abs/2507.02844
* **PRISM: Programmatic Reasoning with Image Sequence Manipulation for LVLM Jailbreaking** |  #
  * Quanchen Zou, Zonghao Ying, Moyang Chen, Wenzhuo Xu, Yisong Xiao, Yakai Li, Deyue Zhang, Dongdong Yang, Zhao Liu, Xiangzheng Zhang
  * 360 AI Security Lab, Beihang University, Wenzhou-Kean University, University of the Chinese Academy of Sciences
  * [Arxiv2025] https://arxiv.org/abs/2507.21540
* **JPS: Jailbreak Multimodal Large Language Models with Collaborative Visual Perturbation and Textual Steering** |  #
  * Renmiao Chen, Shiyao Cui, Xuancheng Huang, Chengwei Pan, Victor Shea-Jay Huang, QingLin Zhang, Xuan Ouyang, Zhexin Zhang, Hongning Wang, Minlie Huang
  * Tsinghua University, Beihang University
  * [Arxiv2025] https://arxiv.org/abs/2508.05087
* **FORCE: Transferable Visual Jailbreaking Attacks via Feature Over-Reliance Correction** |  #
  * Runqi Lin, Alasdair Paren, Suqin Yuan, Muyang Li, Philip Torr, Adel Bibi, Tongliang Liu
  * The University of Sydney, University of Oxford
  * [Arxiv2025] https://arxiv.org/abs/2509.21029
* **Effective and Stealthy One-Shot Jailbreaks on Deployed Mobile Vision-Language Agents** |  #
  * Renhua Ding, Xiao Yang, Zhengwei Fang, Jun Luo, Kun He, Jun Zhu
  * Huazhong University of Science and Technology, Tsinghua University
  * [Arxiv2025] https://arxiv.org/abs/2510.07809
* **Untargeted Jailbreak Attack** |  #
  * Xinzhe Huang, Wenjing Hu, Tianhang Zheng, Kedong Xiu, Xiaojun Jia, Di Wang, Zhan Qin, Kui Ren
  * Zhejiang University, Nanjing University of Science and Technology, Nanyang Technological University, King Abdullah University of Science and Technology
  * [Arxiv2025] https://arxiv.org/abs/2510.02999
* **VisualDAN: Exposing Vulnerabilities in VLMs with Visual-Driven DAN Commands** | #
  * Aofan Liu, Lulu Tang
  * Beijing Academy of Artificial Intelligence
  * [Arxiv2025] http://arxiv.org/abs/2510.09699
* **Enhanced MLLM Black-Box Jailbreaking Attacks and Defenses** |  #
  * Xingwei Zhong, Kar Wai Fok, Vrizlynn L.L. Thing
  * Cybersecurity Strategic Technology Centre
  * [Arxiv2025] https://arxiv.org/abs/2510.21214
* **Beyond Text: Multimodal Jailbreaking of Vision-Language and Audio Models through Perceptually Simple Transformations** |  #
  * Divyanshu Kumar, Shreyas Jena, Nitin Aravind Birur, Tanay Baswa, Sahil Agarwal, Prashanth Harshangi
  * Enkrypt AI
  * [Arxiv2025] https://arxiv.org/abs/2510.20223
* **Speech-Audio Compositional Attacks on Multimodal LLMs and Their Mitigation with SALMONN-Guard** |  #
  * Yudong Yang, Xuezhen Zhang, Zhifeng Han, Siyin Wang, Jimin Zhuang, Zengrui Jin, Jing Shao, Guangzhi Sun, Chao Zhang
  * Tsinghua University, Shanghai Artificial Intelligence Laboratory, University of Cambridge
  * [Arxiv2025] https://arxiv.org/abs/2511.10222
* **Why does weak-OOD help? A Further Step Towards Understanding Jailbreaking VLMs** |  #
  * Yuxuan Zhou, Yuzhao Peng, Yang Bai, Kuofeng Gao, Yihao Zhang, Yechao Zhang, Xun Chen, Tao Yu, Tao Dai, Shu-Tao Xia
  * Tsinghua University, ByteDance, Peking University, Nanyang Technological University, CASIA, Shenzhen University
  * [Arxiv2025] https://arxiv.org/abs/2511.08367
* **Jailbreaking Large Vision Language Models in Intelligent Transportation Systems** |  #
  * Badhan Chandra Das, Md Tasnim Jawad, Md Jueal Mia, M. Hadi Amini, Yanzhao Wu
  * Florida International University
  * [Arxiv2025] https://arxiv.org/abs/2511.13892
* **VRSA: Jailbreaking Multimodal Large Language Models through Visual Reasoning Sequential Attack** |  #
  * Shiji Zhao, Shukun Xiong, Yao Huang, Yan Jin, Zhenyu Wu, Jiyang Guan, Ranjie Duan, Jialing Tao, Hui Xue, Xingxing Wei
  * Beihang University
  * [Arxiv2025] https://arxiv.org/abs/2512.05853
* **Rethinking Jailbreak Detection of Large Vision Language Models with Representational Contrastive Scoring** |  #
  * Peichun Hua, Hao Li, Shanghao Shi, Zhiyuan Yu, Ning Zhang
  * Washington University in St. Louis, Texas A&M University
  * [Arxiv2025] https://arxiv.org/abs/2512.12069
* **How to Trick Your AI TA: A Systematic Study of Academic Jailbreaking in LLM Code Evaluation** | #
  * Devanshu Sahoo, Vasudev Majhi, Arjun Neekhra, Yash Sinha, Murari Mandal, Dhruv Kumar
  * BITS Pilani, KIIT University
  * [Arxiv2025] http://arxiv.org/abs/2512.10415
* **Fully Unleashing the Multimodal Attacker: Meta-Adaptive Jailbreaking of Vision-Language Models** | #
  * Benlei Cui, Shen Pang, Yuke Wang, Xuemei Dong, Yuwen Zhai, Jingqun Tang, Haiyang Yu, Hui Xue, Longtao Huang, Haiwen Hong
  * Alibaba Group, Zhejiang Gongshang University
  * [EMNLP2026] https://arxiv.org/abs/2608.27531
* **Text-Anchored Semantic Perturbations for Transferable Jailbreak Attacks on Multimodal Large Language Models** | #
  * Wenyun Li, Guiping Cao, Xiangyuan Lan, Zheng Zhang
  * Harbin Institute of Technology, Pengcheng Laboratory, Pazhou Laboratory (Huangpu)
  * [EMNLP2026] https://arxiv.org/abs/2608.22312
* **DIVA: Exploiting Cross-Step Conditional Propagation for Visual Jailbreaks in Discrete Diffusion Vision-Language Models** | #
  * Guorui Song, Runqing Tang, Jingye Zhang, Luyuan Zhang, Feice Huang, Cong Ray, Guocun Wang, Dake Zhong, Choo Sin Wai, Bingquan Dai, Chuming Wang, Tongxu Lin, Wanyu Guo, Haoqian Wang
  * Tsinghua University, Beijing University of Posts and Telecommunications
  * [EMNLP2026] https://arxiv.org/abs/2609.05525
* **Multi-turn Jailbreaking Attack in Multi-Modal Large Language Models** | #
  * Badhan Chandra Das, Md Tasnim Jawad, Joaquin Molto, M. Hadi Amini, Yanzhao Wu
  * Florida International University
  * [Arxiv2026] https://arxiv.org/abs/2601.05339
* **GAMBIT: A Gamified Jailbreak Framework for Multimodal Large Language Models** | #
  * Xiangdong Hu, Yangyang Jiang, Qin Hu, Xiaojun Jia
  * Georgia State University, Nanyang Technological University
  * [Arxiv2026] https://arxiv.org/abs/2601.03416
* **When the Prompt Becomes Visual: Vision-Centric Jailbreak Attacks for Large Image Editing Models** | #
  * Jiacheng Hou, Yining Sun, Ruochong Jin, Haochen Han, Fangming Liu, Wai Kin Victor Chan, Alex Jinpeng Wang
  * Tsinghua University, Peng Cheng Laboratory, Central South University
  * [Arxiv2026] https://arxiv.org/abs/2602.10179
* **Reasoning-Oriented Programming: Chaining Semantic Gadgets to Jailbreak Large Vision Language Models** | #
  * Quanchen Zou, Moyang Chen, Zonghao Ying, Wenzhuo Xu, Yisong Xiao, Deyue Zhang, Dongdong Yang, Zhao Liu, Xiangzheng Zhang
  * 360 AI Security Lab, Wenzhou-Kean University, Beihang University
  * [Arxiv2026] https://arxiv.org/abs/2603.09246
* **Every Picture Tells a Dangerous Story: Memory-Augmented Multi-Agent Jailbreak Attacks on VLMs** | #
  * Jianhao Chen, Haoyang Chen, Hanjie Zhao, Haozhe Liang, Tieyun Qian
  * Wuhan University, Tianjin University, University of the Chinese Academy of Sciences
  * [Arxiv2026] https://arxiv.org/abs/2604.12616
* **Same Model, Different Weakness: How Language and Modality Reshape the Jailbreak Attack Surface in Frontier MLLMs** | #
  * Casey Ford, Madison Van Doren, Sicheng Jin, Emily Dix
  * Appen
  * [Arxiv2026] https://arxiv.org/abs/2605.23157
* **GPO-V: Jailbreak Diffusion Vision Language Model by Global Probability Optimization** | #
  * Yu Pan, Andi Zhang, Yi Wang, Sibei Yang, Wenjie Wang
  * ShanghaiTech University, University of Warwick, SUN YAT-SEN UNIVERSITY
  * [Arxiv2026] https://arxiv.org/abs/2605.07399
* **Jailbreaking Multimodal Large Language Models using Multi-Clip Video** | #
  * Choongwon Kang, Seungjong Sun, Hyunmin Jun, Jang Hyun Kim
  * Sungkyunkwan University
  * [Arxiv2026] https://arxiv.org/abs/2606.02111
* **Overloading Large Vision-Language Models for Jailbreaking** | #
  * Haoyu Zhang, Yangyang Guo, Mohan Kankanhalli
  * National University of Singapore, Beihang University
  * [Arxiv2026] https://arxiv.org/abs/2607.02961
* **TempJail: Temporal Jailbreak Attack against Large Vision-Language Models via Subtitle Scheduling** | #
  * Ling Zhou, Yihao Huang, Jingling Sun, Zhiwen Tian, Yi Zeng, Qihe Liu, Shijie Zhou
  * University of Electronic Science and Technology of China, East China Normal University
  * [Arxiv2026] https://arxiv.org/abs/2608.19737

## Prompt-Injection
* **Abusing Images and Sounds for Indirect Instruction Injection in Multi-Modal LLMs** | 
  * Eugene Bagdasaryan, Tsung-Yin Hsieh, Ben Nassi, Vitaly Shmatikov
  * Cornell Tech
  * [Arxiv2023] https://arxiv.org/abs/2307.10490
* **Can Language Models be Instructed to Protect Personal Information?** | 
  * Yang Chen, Ethan Mendes, Sauvik Das, Wei Xu, Alan Ritter
  * Georgia Institute of Technology, Carnegie Mellon University
  * [Arxiv2023] https://arxiv.org/abs/2310.02224
* **FigStep: Jailbreaking Large Vision-language Models via Typographic Visual Prompts** | [Github](https://github.com/ThuCCSLab/FigStep)
  * Yichen Gong, Delong Ran, Jinyuan Liu, Conglei Wang, Tianshuo Cong, Anyu Wang, Sisi Duan, Xiaoyun Wang
  * Tsinghua University, Shandong University, Carnegie Mellon University
  * [Arxiv2023] https://arxiv.org/abs/2311.05608
* **MM-SafetyBench: A Benchmark for Safety Evaluation of Multimodal Large Language Models** | [Github](https://github.com/isXinLiu/MM-SafetyBench)
  * Xin Liu, Yichen Zhu, Jindong Gu, Yunshi Lan, Chao Yang, Yu Qiao
  * Shanghai AI Laboratory, East China Normal University, Midea Group, University of Oxford
  * [Arxiv2023] https://arxiv.org/abs/2311.17600
* **MLLM-Protector: Ensuring MLLM's Safety without Hurting Performance** | [Github](https://github.com/pipilurj/MLLM-protector)
  * Renjie Pi, Tianyang Han, Yueqi Xie, Rui Pan, Qing Lian, Hanze Dong, Jipeng Zhang, Tong Zhang
  * The Hong Kong University of Science and Technology, University of Illinois at Urbana-Champaign, The Hong Kong Polytechnic University
  * [Arxiv2024] https://arxiv.org/abs/2401.02906
* **Vision-LLMs Can Fool Themselves with Self-Generated Typographic Attacks** | [Github](https://github.com/mqraitem/Self-Gen-Typo-Attack)
  * Maan Qraitem, Nazia Tasnim, Piotr Teterwak, Kate Saenko, Bryan A. Plummer
  * Boston University
  * [Arxiv2024] https://arxiv.org/abs/2402.00626
* **Safeguarding Vision-Language Models Against Patched Visual Prompt Injectors** | 
  * Jiachen Sun, Changsheng Wang, Jiongxiao Wang, Yiwei Zhang, Chaowei Xiao
  * University of Michigan Ann arbor, University of Wisconsin Madison, University of Science and Technology of China
  * [Arxiv2024] https://arxiv.org/abs/2405.10529
* **Empirical Analysis of Large Vision-Language Models against Goal Hijacking via Visual Prompt Injection** | 
  * Subaru Kimura, Ryota Tanaka, Shumpei Miyawaki, Jun Suzuki, Keisuke Sakaguchi
  * Tohoku University, NTT Corporation
  * [Arxiv2024] https://arxiv.org/abs/2408.03554
* **Manipulation Facing Threats: Evaluating Physical Vulnerabilities in End-to-End Vision Language Action Models** | 
  * Hao Cheng, Erjia Xiao, Chengyuan Yu, Zhao Yao, Jiahang Cao, Qiang Zhang, Jiaxu Wang, Mengshu Sun, Kaidi Xu, Jindong Gu, Renjing Xu
  * The Hong Kong University of Science and Technology, University of Oxford, Hohai University, Hunan University, Drexel University, Beijing University of Technology
  * [Arxiv2024] https://arxiv.org/abs/2409.13174
* **Exploring the Transferability of Visual Prompting for Multimodal Large Language Models** | [Github](https://github.com/zycheiheihei/Transferable-Visual-Prompting) 
  * Yichi Zhang, Yinpeng Dong, Siyuan Zhan, Tianzan Min, Hang Su, Jun Zhu
  * Tsinghua University, RealAI, Pazhou Laboratory (Huangpu)
  * [CVPR2024] https://openaccess.thecvf.com/content/CVPR2024/papers/Zhang_Exploring_the_Transferability_of_Visual_Prompting_for_Multimodal_Large_Language_CVPR_2024_paper.pdf
* **Pandora's Box: Towards Building Universal Attackers against Real-World Large Vision-Language Models** | 
  * Daizong Liu, Mingyu Yang, Xiaoye Qu, Pan Zhou, Xiang Fang, Keke Tang, Yao Wan, Lichao Sun
  * Peking University, Huazhong University of Science and Technology, Nanyang Technological University, Guangzhou University, Lehigh University
  * [NeurIPS2024] https://openreview.net/forum?id=gDpWYpocE1
* **Effective Black-Box Multi-Faceted Attacks Breach Vision Large Language Model Guardrails** | 
  * Yijun Yang, Lichao Wang, Xiao Yang, Lanqing Hong, Jun Zhu
  * Tsinghua University, Huawei Noah’s Ark Lab
  * [Arxiv2025] https://arxiv.org/abs/2502.05772
* **Manipulating Multimodal Agents via Cross-Modal Prompt Injection** |  #
  * Le Wang, Zonghao Ying, Tianyuan Zhang, Siyuan Liang, Shengshan Hu, Mingchuan Zhang, Aishan Liu, Xianglong Liu
  * Beihang University, National University of Singapore, Huazhong University of Science and Technology, Henan University of Science and Technology
  * [Arxiv2025] https://arxiv.org/abs/2504.14348
* **EnvInjection: Environmental Prompt Injection Attack to Multi-modal Web Agents** |  #
  * Xilong Wang, John Bloch, Zedian Shao, Yuepeng Hu, Shuyan Zhou, Neil Zhenqiang Gong
  * Duke University
  * [Arxiv2025] https://arxiv.org/abs/2505.11717
* **Invisible Injections: Exploiting Vision-Language Models Through Steganographic Prompt Embedding** |  #
  * Chetan Pathade
  * CMU
  * [Arxiv2025] https://arxiv.org/abs/2507.22304
* **AgentTypo: Adaptive Typographic Prompt Injection Attacks against Black-box Multimodal Agents** |  #
  * Yanjie Li, Yiming Cao, Dong Wang, Bin Xiao
  * Hong Kong Polytechnic University
  * [Arxiv2025] https://arxiv.org/abs/2510.04257
* **Physical Prompt Injection Attacks on Large Vision-Language Models** |  #
  * Chen Ling, Kai Hu, Hangcheng Liu, Xingshuo Han, Tianwei Zhang, Changhai Ou
  * Wuhan University, Nanyang Technological University, Nanjing University of Aeronautics and Astronautics
  * [Arxiv2026] https://arxiv.org/abs/2601.17383
* **Multi-Turn Adaptive Prompting Attack on Large Vision-Language Models** |  #
  * In Chong Choi, Jiacheng Zhang, Feng Liu, Yiliao Song
  * The University of Melbourne, The University of Adelaide
  * [Arxiv2026] https://arxiv.org/abs/2602.14399
* **Image-based Prompt Injection: Hijacking Multimodal LLMs through Visually Embedded Adversarial Instructions** |  #
  * Neha Nagaraja, Lan Zhang, Zhilong Wang, Bo Zhang, Pawan Patil
  * Northern Arizona University, Bytedance
  * [Arxiv2026] https://arxiv.org/abs/2603.03637
* **Adversarial Prompt Injection Attack on Multimodal Large Language Models** |  #
  * Meiwen Ding, Song Xia, Chenqi Kong, Xudong Jiang
  * Nanyang Technological University
  * [Arxiv2026] https://arxiv.org/abs/2603.29418
* **A Cross-Modal Prompt Injection Attack against Large Vision-Language Models with Image-Only Perturbation** |  #
  * Hao Yang, Zhuo Ma, Yang Liu, Yilong Yang, Guancheng Wang, JianFeng Ma
  * Xidian University
  * [Arxiv2026] https://arxiv.org/abs/2605.16090

## Data-Poisoning
* **Shadowcast: Stealthy Data Poisoning Attacks Against Vision-Language Models** | [Github](https://github.com/umd-huang-lab/VLM-Poisoning)
  * Yuancheng Xu, Jiarui Yao, Manli Shu, Yanchao Sun, Zichu Wu, Ning Yu, Tom Goldstein, Furong Huang
  * University of Maryland, College Park, JPMorgan AI Research, University of Waterloo, Salesforce Research
  * [Arxiv2024] https://arxiv.org/abs/2402.06659
* **PoisonedRAG: Knowledge Poisoning Attacks to Retrieval-Augmented Generation of Large Language Models** | [Github](https://github.com/sleeepeer/PoisonedRAG)
  * Wei Zou, Runpeng Geng, Binghui Wang, Jinyuan Jia
  * Pennsylvania State University, Wuhan University, Illinois Institute of Technology
  * [Arxiv2024] https://arxiv.org/abs/2402.07867
* **Test-Time Backdoor Attacks on Multimodal Large Language Models** | [Github](https://github.com/sail-sg/AnyDoor)
  * Dong Lu, Tianyu Pang, Chao Du, Qian Liu, Xianjun Yang, Min Lin
  * Southern University of Science and Technology, Sea AI Lab, University of California
  * [Arxiv2024] https://arxiv.org/abs/2402.08577
* **VL-Trojan: Multimodal Instruction Backdoor Attacks against Autoregressive Visual Language Models** | 
  * Jiawei Liang, Siyuan Liang, Man Luo, Aishan Liu, Dongchen Han, Ee-Chien Chang, Xiaochun Cao
  * Sun Yat-sen University
  * [Arxiv2024] https://arxiv.org/abs/2402.13851
* **Physical Backdoor Attack can Jeopardize Driving with Vision-Large-Language Models** | 
  * Zhenyang Ni, Rui Ye, Yuxi Wei, Zhen Xiang, Yanfeng Wang, Siheng Chen
  * Shanghai Jiao Tong University, University of Illinois Urbana-Champaign, Shanghai AI Laboratory, Multi-Agent Governance & Intelligence Crew
  * [Arxiv2024] https://arxiv.org/abs/2404.12916
* **Revisiting Backdoor Attacks against Large Vision-Language Models** | 
  * Siyuan Liang, Jiawei Liang, Tianyu Pang, Chao Du, Aishan Liu, Ee-Chien Chang, Xiaochun Cao
  * National University of Singapore, Sun Yat-sen University, Beihang University
  * [Arxiv2024] https://arxiv.org/abs/2406.18844
* **TrojVLM: Backdoor Attack Against Vision Language Models** |  #
  * Weimin Lyu, Lu Pang, Tengfei Ma, Haibin Ling, Chao Chen
  * Stony Brook University
  * [ECCV2024] https://link.springer.com/chapter/10.1007/978-3-031-73650-6_27
* **Membership Inference Attacks against Large Vision-Language Models** | [Github](https://github.com/LIONS-EPFL/VL-MIA) 
  * Zhan Li, Yongtao Wu, Yihang Chen, Francesco Tonin, Elias Abad Rocamora, Volkan Cevher
  * University of California
  * [NeurIPS2024] https://arxiv.org/abs/2411.02902
* **Membership Inference Attacks Against Vision-Language Models** | [Github](https://github.com/YukeHu/vlm_mia) 
  * Yuke Hu, Zheng Li, Zhihao Liu, Yang Zhang, Zhan Qin, Kui Ren, Chun Chen
  * Zhejiang University, Shandong University, CISPA Helmholtz Center for Information Security
  * [USENIX'25] https://arxiv.org/abs/2501.18624
* **Backdooring Vision-Language Models with Out-Of-Distribution Data** |  #
  * Weimin Lyu, Jiachen Yao, Saumya Gupta, Lu Pang, Tao Sun, Lingjie Yi, Lijie Hu, Haibin Ling, Chao Chen
  * Stony Brook University, King Abdullah University of Science and Technology
  * [ICLR2025] https://openreview.net/forum?id=tZozeR3VV7
* **Stealthy Backdoor Attack in Self-Supervised Learning Vision Encoders for Large Vision Language Models** |  #
  * Zhaoyi Liu, Huan Zhang
  * University of Illinois Urbana-Champaign
  * [Arxiv2025] https://arxiv.org/abs/2502.18290
* **Spa-VLM: Stealthy Poisoning Attacks on RAG-based VLM** |  #
  * Lei Yu, Yechao Zhang, Ziqi Zhou, Yang Wu, Wei Wan, Minghui Li, Shengshan Hu, Pei Xiaobing, Jing Wang
  * Huazhong University of Science and Technology
  * [Arxiv2025] https://arxiv.org/abs/2505.23828
* **Backdoor Attack on Vision Language Models with Stealthy Semantic Manipulation** |  #
  * Zhiyuan Zhong, Zhen Sun, Yepang Liu, Xinlei He, Guanhong Tao
  * University of Utah, Hong Kong University of Science and Technology (Guangzhou), Southern University of Science and Technology
  * [Arxiv2025] https://arxiv.org/abs/2506.07214
* **Poisoning Prompt-Guided Sampling in Video Large Language Models** |  #
  * Yuxin Cao, Wei Song, Jingling Xue, Jin Song Dong
  * National University of Singapore, University of New South Wales, CSIRO’s Data61
  * [Arxiv2025] https://arxiv.org/abs/2509.20851
* **TabVLA: Targeted Backdoor Attacks on Vision-Language-Action Models** |  #
  * Zonghuan Xu, Xiang Zheng, Xingjun Ma, Yu-Gang Jiang
  * Fudan University, City University of Hong Kong
  * [Arxiv2025] https://arxiv.org/abs/2510.10932
* **Visual Backdoor Attacks on MLLM Embodied Decision Making via Contrastive Trigger Learning** |  #
  * Qiusi Zhan, Hyeonjeong Ha, Rui Yang, Sirui Xu, Hanyang Chen, Liang-Yan Gui, Yu-Xiong Wang, Huan Zhang, Heng Ji, Daniel Kang
  * University of Illinois Urbana-Champaign
  * [Arxiv2025] https://arxiv.org/abs/2510.27623
* **MTAttack: Multi-Target Backdoor Attacks against Large Vision-Language Models** |  #
  * Zihan Wang, Guansong Pang, Wenjun Miao, Jin Zheng, Xiao Bai
  * Beihang University, Singapore Management University
  * [Arxiv2025] https://arxiv.org/abs/2511.10098
* **AGMark: Attention-Guided Dynamic Watermarking for Large Vision-Language Models** |  #
  * Yue Li, Xin Yi, Dongsheng Shi, Yongyi Cui, Gerard de Melo, Linlin Wang
  * East China Normal University, University of Potsdam
  * [Arxiv2026] https://arxiv.org/abs/2602.09611
* **Single-Sample Black-Box Membership Inference Attack against Vision-Language Models via Cross-modal Semantic Alignment** |  #
  * Jiaqing Li, Yajuan Lu, Xiaochuan Shi, Gang Wu, ZhongYuan Wang, Chao Liang
  * Wuhan University, Tarim University
  * [Arxiv2026] https://arxiv.org/abs/2605.17341
* **DistractMIA: Black-Box Membership Inference on Vision-Language Models via Semantic Distraction** |  #
  * Hongyi Tang, Zhihao Zhu, Yi Yang
  * The Hong Kong University of Science and Technology
  * [Arxiv2026] https://arxiv.org/abs/2605.12574
* **Cross-Modal Backdoors in Multimodal Large Language Models** |  #
  * Runhe Wang, Li Bai, Haibo Hu, Songze Li
  * Southeast University, The Hong Kong Polytechnic University
  * [Arxiv2026] https://arxiv.org/abs/2605.07490
* **COMPASS: Membership Inference Attack Against Vision Large Language Models via Adaptive Noise Calibration** |  #
  * Damien Lo, Hong Kyu Lee, Ruixuan Liu, Li Xiong
  * Emory University
  * [Arxiv2026] https://arxiv.org/abs/2610.17332
* **Detecting Chain-of-Thought Hijacking in Backdoored Multimodal Large Reasoning Models** |  #
  * Zhifang Zhang, Qi Wei, Weitong Chen, Olaf Maennel, Wei Emma Zhang, Zuomin Ren, Lei Feng, Miao Xu
  * The University of Queensland, Nanyang Technological University, Adelaide University, Tencent, Southeast University
  * [Arxiv2026] https://arxiv.org/abs/2610.16598
* **Context-Shielded Backdoor Attack against Large Vision-Language Models** |  #
  * Zhifang Zhang, Qiang Huang, Chenpeng Wang, Weitong Chen, Olaf Maennel, Wei Emma Zhang, Lei Feng, Lei Zhang, Miao Xu
  * The University of Queensland, Fudan University, YiXin-AILab, Adelaide University, Southeast University
  * [Arxiv2026] https://arxiv.org/abs/2611.01252

## Special-Attacks-For-LVLM-Applications
* **Physical Backdoor Attack can Jeopardize Driving with Vision-Large-Language Models** | 
  * Zhenyang Ni, Rui Ye, Yuxi Wei, Zhen Xiang, Yanfeng Wang, Siheng Chen
  * Shanghai Jiao Tong University, University of Illinois Urbana-Champaign, Shanghai AI Laboratory, Multi-Agent Governance & Intelligence Crew
  * [Arxiv2024] https://arxiv.org/abs/2404.12916
* **Towards Transferable Attacks Against Vision-LLMs in Autonomous Driving with Typography** | 
  * Nhat Chung, Sensen Gao, Tuan-Anh Vu, Jie Zhang, Aishan Liu, Yun Lin, Jin Song Dong, Qing Guo
  * A*STAR, VNU-HCM, Nankai University, HKUST, Nanyang Technological University, Beihang University, Shanghai Jiao Tong University, National University of Singapore
  * [Arxiv2024] https://arxiv.org/abs/2405.14169
* **PG-Attack: A Precision-Guided Adversarial Attack Framework Against Vision Foundation Models for Autonomous Driving** | 
  * Jiyuan Fu, Zhaoyu Chen, Kaixun Jiang, Haijing Guo, Shuyong Gao, Wenqiang Zhang
  * Fudan University
  * [Arxiv2024] https://arxiv.org/abs/2407.13111
* **Visual Adversarial Attack on Vision-Language Models for Autonomous Driving** | 
  * Tianyuan Zhang, Lu Wang, Xinwei Zhang, Yitong Zhang, Boyi Jia, Siyuan Liang, Shengshan Hu, Qiang Fu, Aishan Liu, Xianglong Liu
  * Beihang University, National University of Singapore, Huazhong University of Science and Technology
  * [Arxiv2024] https://arxiv.org/abs/2411.18275
* **AutoTrust: Benchmarking Trustworthiness in Large Vision Language Models for Autonomous Driving** | [Github](https://github.com/taco-group/AutoTrust) 
  * Shuo Xing, Hongyuan Hua, Xiangbo Gao, Shenzhe Zhu, Renjie Li, Kexin Tian, Xiaopeng Li, Heng Huang, Tianbao Yang, Zhangyang Wang, Yang Zhou, Huaxiu Yao, Zhengzhong Tu
  * Texas A&M University, University of Toronto, University of Michigan, University of Wisconsin-Madison, University of Maryland, University of Texas at Austin, University of North Carolina at Chapel Hill
  * [Arxiv2024] https://arxiv.org/abs/2412.15206
* **Black-Box Adversarial Attack on Vision Language Models for Autonomous Driving** | 
  * Lu Wang, Tianyuan Zhang, Yang Qu, Siyuan Liang, Yuwei Chen, Aishan Liu, Xianglong Liu, Dacheng Tao
  * Beihang University, National University of Singapore, Aviation Industry Development Research Center of China, Nanyang Technological University
  * [Arxiv2025] https://arxiv.org/abs/2501.13563
* **On the Safety Concerns of Deploying LLMs/VLMs in Robotics: Highlighting the Risks and Vulnerabilities** | 
  * Xiyang Wu, Ruiqi Xian, Tianrui Guan, Jing Liang, Souradip Chakraborty, Fuxiao Liu, Brian M. Sadler, Dinesh Manocha, Amrit Bedi
  * University of Maryland
  * [VLADR2024] https://openreview.net/forum?id=4FpuOMoxsX
* **Exploring the Robustness of Decision-Level Through Adversarial Attacks on LLM-Based Embodied Models** | 
  * Shuyuan Liu, Jiawei Chen, Shouwei Ruan, Hang Su, Zhaoxia Yin
  * East China Normal University, Beihang University, Tsinghua University
  * [ACMMM2024] https://arxiv.org/abs/2405.19802
* **Towards Physically-Realizable Adversarial Attacks in Embodied Vision Navigation** | 
  * Meng Chen, Jiawei Tu, Chao Qi, Yonghao Dang, Feng Zhou, Wei Wei, Jianqin Yin
  * Beijing University of Posts and Telecommunications, China Academy of Railway Sciences Corporation Limited
  * [Arxiv2024] https://arxiv.org/abs/2409.10071
* **Manipulation Facing Threats: Evaluating Physical Vulnerabilities in End-to-End Vision Language Action Models** | 
  * Hao Cheng, Erjia Xiao, Chengyuan Yu, Zhao Yao, Jiahang Cao, Qiang Zhang, Jiaxu Wang, Mengshu Sun, Kaidi Xu, Jindong Gu, Renjing Xu
  * The Hong Kong University of Science and Technology, University of Oxford, Hohai University, Hunan University, Drexel University, Beijing University of Technology
  * [Arxiv2024] https://arxiv.org/abs/2409.13174
* **TrojanRobot: Physical-World Backdoor Attacks Against VLM-based Robotic Manipulation** | [Github](https://trojanrobot.github.io/index.html#physical) 
  * Xianlong Wang, Hewen Pan, Hangtao Zhang, Minghui Li, Shengshan Hu, Ziqi Zhou, Lulu Xue, Peijin Guo, Yichen Wang, Wei Wan, Aishan Liu, Leo Yu Zhang
  * Huazhong University of Science and Technology, Beihang University, Griffith University
  * [Arxiv2024] https://arxiv.org/abs/2411.11683
* **Exploring the Adversarial Vulnerabilities of Vision-Language-Action Models in Robotics** | 
  * Taowen Wang, Dongfang Liu, James Chenhao Liang, Wenhao Yang, Qifan Wang, Cheng Han, Jiebo Luo, Ruixiang Tang
  * Rochester Institute of Technology, U.S. Naval Research Laboratory, Lamar University, Meta AI, University of Missouri - Kansas City, University of Rochester, Rutgers University
  * [Arxiv2024] https://arxiv.org/abs/2411.13587
* **BadRobot: Jailbreaking Embodied LLMs in the Physical World** | [Github](https://embodied-llms-safety.github.io/) 
  * Hangtao Zhang, Chenyu Zhu, Xianlong Wang, Ziqi Zhou, Changgan Yin, Minghui Li, Lulu Xue, Yichen Wang, Shengshan Hu, Aishan Liu, Peijin Guo, Leo Yu Zhang
  * Huazhong University of Science and Technology, Griffith University, Beihang University
  * [ICLR2025] https://arxiv.org/abs/2407.20242
* **Medical MLLM is Vulnerable: Cross-Modality Jailbreak and Mismatched Attacks on Medical Multimodal Large Language Models** | [Github](https://github.com/dirtycomputer/O2M_attack)
  * Xijie Huang, Xinyuan Wang, Hantao Zhang, Yinghao Zhu, Jiawen Xi, Jingkun An, Hao Wang, Hao Liang, Chengwei Pan
  * Beihang University, University of Science and Technology of China, Peking University
  * [Arxiv2024] https://arxiv.org/abs/2405.20775
* **CARES: A Comprehensive Benchmark of Trustworthiness in Medical Vision Language Models** | [Github](https://cares-ai.github.io/)
  * Peng Xia, Ze Chen, Juanxi Tian, Yangrui Gong, Ruibo Hou, Yue Xu, Zhenbang Wu, Zhiyuan Fan, Yiyang Zhou, Kangyu Zhu, Wenhao Zheng, Zhaoyang Wang, Xiao Wang, Xuchao Zhang, Chetan Bansal, Marc Niethammer, Junzhou Huang, Hongtu Zhu, Yun Li, Jimeng Sun, Zongyuan Ge, Gang Li, James Zou, Huaxiu Yao
  * UNC-Chapel Hill, Monash University, Brown University, University of Washington, Microsoft Research, UT Arlington, UIUC, Stanford University, HKUST
  * [NeurIPS2024] https://arxiv.org/abs/2406.06007
* **Medical Multimodal Model Stealing Attacks via Adversarial Domain Alignment** | 
  * Yaling Shen, Zhixiong Zhuang, Kun Yuan, Maria-Irina Nicolae, Nassir Navab, Nicolas Padoy, Mario Fritz
  * Bosch Center for Artificial Intelligence, Technical University of Munich, Munich Center for Machine Learning, Saarland University, University of Strasbourg, IHU Strasbourg, CISPA Helmholtz Center for Information Security
  * [Arxiv2025] https://arxiv.org/abs/2502.02438
* **PhysPatch: A Physically Realizable and Transferable Adversarial Patch Attack for Multimodal Large Language Models-based Autonomous Driving Systems** |    #
  * Qi Guo, Xiaojun Jia, Shanmin Pang, Simeng Qin, Lin Wang, Ju Jia, Yang Liu, Qing Guo
  * Xi’an Jiaotong University, Nanyang Technological University, Northeastern University, Hangzhou Dianzi University, Southeast University, A*STAR
  * [Arxiv2025] https://arxiv.org/abs/2508.05167
* **Universal Camouflage Attack on Vision-Language Models for Autonomous Driving** |    #
  * Dehong Kong, Sifan Yu, Siyuan Liang, Jiawei Liang, Jianhou Gan, Aishan Liu, Wenqi Ren
  * SUN YAT-SEN UNIVERSITY, National University of Singapore, Yunnan Normal University, Beihang University
  * [Arxiv2025] https://arxiv.org/abs/2509.20196
* **FreezeVLA: Action-Freezing Attacks against Vision-Language-Action Models** |    #
  * Xin Wang, Jie Li, Zejia Weng, Yixu Wang, Yifeng Gao, Tianyu Pang, Chao Du, Yan Teng, Yingchun Wang, Zuxuan Wu, Xingjun Ma, Yu-Gang Jiang
  * Fudan University, Shanghai AI Lab, Sea AI Lab
  * [Arxiv2025] https://arxiv.org/abs/2509.19870
* **Model-agnostic Adversarial Attack and Defense for Vision-Language-Action Models** |  #
  * Haochuan Xu, Yun Sing Koh, Shuhuai Huang, Zirun Zhou, Di Wang, Jun Sakuma, Jingfeng Zhang
  * The University of Auckland, King Abdullah University of Science and Technology, Tokyo University of Science, RIKEN Center for Advanced Intelligence Project
  * [Arxiv2025] https://arxiv.org/abs/2510.13237
* **TabVLA: Targeted Backdoor Attacks on Vision-Language-Action Models** |  #
  * Zonghuan Xu, Xiang Zheng, Xingjun Ma, Yu-Gang Jiang
  * Fudan University, City University of Hong Kong
  * [Arxiv2025] https://arxiv.org/abs/2510.10932
* **Visual Backdoor Attacks on MLLM Embodied Decision Making via Contrastive Trigger Learning** |  #
  * Qiusi Zhan, Hyeonjeong Ha, Rui Yang, Sirui Xu, Hanyang Chen, Liang-Yan Gui, Yu-Xiong Wang, Huan Zhang, Heng Ji, Daniel Kang
  * University of Illinois Urbana-Champaign
  * [Arxiv2025] https://arxiv.org/abs/2510.27623
* **Are VLMs Ready for Autonomous Driving? An Empirical Study from the Reliability, Data, and Metric Perspectives** | [Github](https://github.com/drive-bench/toolkit)   #
  * Shaoyuan Xie, Lingdong Kong, Yuhao Dong, Chonghao Sima, Wenwei Zhang, Qi Alfred Chen, Ziwei Liu, Liang Pan
  * University of California, Shanghai AI Laboratory, National University of Singapore, Nanyang Technological University, The University of Hong Kong
  * [ICCV2025] https://arxiv.org/abs/2501.04003
* **JPRO: Automated Multimodal Jailbreaking via Multi-Agent Collaboration Framework** |  #
  * Yuxuan Zhou, Yang Bai, Kuofeng Gao, Tao Dai, Shu-Tao Xia
  * Tsinghua University, Shenzhen University, ByteDance
  * [Arxiv2025] https://arxiv.org/abs/2511.07315
* **SlowBA: An efficiency backdoor attack towards VLM-based GUI agents** |  #
  * Junxian Li, Tu Lan, Haozhen Tan, Yan Meng, Haojin Zhu
  * Shanghai Jiao Tong University
  * [Arxiv2026] https://arxiv.org/abs/2603.08316
* **SIF: Semantically In-Distribution Fingerprints for Large Vision-Language Models** |  #
  * Yifei Zhao, Qian Lou, Mengxin Zheng
  * University of Central Florida
  * [Arxiv2026] https://arxiv.org/abs/2604.17041
* **Membership Inference Attacks on Vision-Language-Action Models** |  #
  * Yuefeng Peng, Mingzhe Li, Kejing Xia, Renhao Zhang, Amir Houmansadr
  * University of Massachusetts Amherst, Georgia Institute of Technology
  * [Arxiv2026] https://arxiv.org/abs/2605.07088
* **Partially Observable Adversarial Patch Attacks on Vision-Language-Action Models in Robotics** |  #
  * Xiaofei Wang, Mingliang Han, Tianyu Hao, Yi Yang, Yun-Bo Zhao, Keke Tang
  * University of Science and Technology of China, Guangzhou University
  * [Arxiv2026] https://arxiv.org/abs/2606.03556
* **When Prompts Control Robots: Prompt Injection Attacks in Multi-Agent Robotic Systems** |  #
  * Neha Nagaraja, Amisha Bagari, Hayretdin Bahsi
  * Northern Arizona University, Tallinn University of Technology
  * [Arxiv2026] https://arxiv.org/abs/2608.00747
* **UniTexture: Cross-Task Universal Adversarial Textures for Vision-Language-Action Models** |  #
  * Yukun Dai, Mingzhe Dai, Tianshi Wang, Fengling Li, Jingjing Li, Lei Zhu
  * Tongji University, Mohamed bin Zayed University of Artificial Intelligence, University of Electronic Science and Technology of China
  * [Arxiv2026] https://arxiv.org/abs/2608.13453

## Benchmarks
* **Are Vision-Language Models Safe in the Wild? A Meme-Based Benchmark Study** | [Github](https://github.com/oneonlee/Meme-Safety-Bench)   #
  * DongGeon Lee, Joonwon Jang, Jihae Jeong, Hwanjo Yu
  * POSTECH, LG AI Research
  * [EMNLP2025] https://arxiv.org/abs/2505.15389
* **Benchmarking Gaslighting Attacks Against Speech Large Language Models** |  #
  * Jinyang Wu, Bin Zhu, Xiandong Zou, Qiquan Zhang, Xu Fang, Pan Zhou
  * Singapore Management University, Tongyi Speech Lab, Dalian University of Technology
  * [Arxiv2025] https://arxiv.org/abs/2509.19858
* **AttackVLA: Benchmarking Adversarial and Backdoor Attacks on Vision-Language-Action Models** |  #
  * Jiayu Li, Yunhan Zhao, Xiang Zheng, Zonghuan Xu, Yige Li, Xingjun Ma, Yu-Gang Jiang
  * Fudan University, City University of Hong Kong, Singapore Management University
  * [Arxiv2025] https://arxiv.org/abs/2511.12149
* **BackdoorVLM: A Benchmark for Backdoor Attacks on Vision-Language Models** |  #
  * Juncheng Li, Yige Li, Hanxun Huang, Yunhao Chen, Xin Wang, Yixu Wang, Xingjun Ma, Yu-Gang Jiang
  * Fudan University, Singapore Management University, The University of Melbourne
  * [Arxiv2025] https://arxiv.org/abs/2511.18921
* **VisualLeakBench: Auditing the Fragility of Large Vision-Language Models against PII Leakage and Social Engineering** |  #
  * Youting Wang, Yuan Tang, Yitian Qian, Chen Zhao
  * Northeastern University, Carnegie Mellon University, Boston University, New York University
  * [Arxiv2026] https://arxiv.org/abs/2603.13385
* **PHANTOM: A Large-Scale Dataset of Multimodal Adversarial Attacks for Vision-Language Models** |  #
  * Simone Gallivanone, Hossein Khodadadi, Mauro Dore, Mauro Medda, Nicola Franco
  * The Italian Institute of Artificial Intelligence, HikmaAI S.r.l.
  * [Arxiv2026] https://arxiv.org/abs/2606.24388
* **MVI-Bench: A Comprehensive Benchmark for Evaluating Robustness to Misleading Visual Inputs in LVLMs** | [Github](https://github.com/chenyil6/MVI-Bench)  #
  * Huiyi Chen, Jiawei Peng, Dehai Min, Changchang Sun, Kaijie Chen, Yan Yan, Xu Yang, Lu Cheng
  * UIUC, UIC, Southeast University
  * [ICML2026] https://arxiv.org/abs/2511.14159
