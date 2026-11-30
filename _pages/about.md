---
permalink: /
title: ""
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

I am currently an associate professor at the School of Information and Artificial Intelligence, Yangzhou University. I am also a member of the Software and Security Research Group ([RISS](https://riss.yzu.edu.cn/)). I got my Ph.D degree in June 2019 from the School of Computer Science and Technology, China University of Mining and Technology, China. I was very fortunate to work under the supervision of Prof. Shujuan Jiang. From June 2023 to May 2024, I was a visiting student of Prof. [David Lo](http://www.mysmu.edu/faculty/davidlo/) at Singapore Management University. I am open to collaboration and communication. If you want to share awesome ideas, feel free to contact me.

# 📚 Research Interest
My research lies in Software Security, Software Testing, and CodeLLM Security. I have published over 30 papers at international conferences and journals such as ICSE, S&P, ASE, SANER, TOSEM, TSE, ESE, JSS, IST, and FCS.
# 🔥 News
- <span style="color:#B00C00">[*2026*]</span> &nbsp;🎉 Several papers published in **JSS**, **Automated Software Engineering**, and **Empirical Software Engineering**!
- <span style="color:#B00C00">[*2026*]</span> &nbsp;Our paper won the ACM SIGSOFT Distinguish Paper Award🏆 from ICSE 2026!
- <span style="color:#B00C00">[*2024*]</span> &nbsp;🎉 Our paper **ChatBR** was published at **ASE 2024**!
- <span style="color:#B00C00">[*2023*]</span> &nbsp;🎉 Our paper **TemLock** was published at **SANER 2023**!


# 📝 Selected Publications
💌 <span style="color:#ff00fc">refers to the corresponding author</span>  
## Conference
- `ASE'24` **ChatBR: Automated Assessment and Improvement of Bug Report Quality Using ChatGPT**. <a class="media" href="" target="_blank"></a>   
  <span style="color:blue">Lili Bo</span>, Wangjie Ji, Xiaobing Sun, Ting Zhang, Xiaoxue Wu, and Ying Wei.  
  In *Proceedings of the 39th ACM/IEEE International Conference on Automated Software Engineering (ASE)*, 2024, 1472-1483. (<span style="color:#B00C00">CCF-A</span>)  
- `QRS'24` **A Software Bug Fixing Approach Based on Knowledge-Enhanced Large Language Models**. <a class="media" href="" target="_blank"></a>   
  <span style="color:blue">Lili Bo</span>, Yuting He, Xiaobing Sun, Wangjie Ji, and Xiaohan Wu.  
  In *Proceedings of the 31st IEEE International Conference on Software Quality, Reliability and Security (QRS)*, 2024, 169-179.  
- `SANER'23` **TemLock: A Lightweight Template-based Approach for Fixing Deadlocks Caused by ReentrantLock**. <a class="media" href="" target="_blank"></a>   
  <span style="color:blue">Lili Bo</span>, Yanchi Yuan, Xiaobing Sun, Hao Xie, and Bin Li.  
  In *Proceedings of the 30th IEEE International Conference on Software Analysis, Evolution and Reengineering (SANER)*, 2023.  
- `ICSE'26` **Well Begun is Half Done: Location-Aware and Trace-Guided Iterative Automated Vulnerability Repair**. <a class="media" href="" target="_blank"></a>   
  Zhenlei Ye, Xiaobing Sun, Sicong Cao, <span style="color:blue">Lili Bo</span>, and Bin Li.  
  In *Proceedings of the 48th IEEE/ACM International Conference on Software Engineering (ICSE)*, 2026. (<span style="color:#B00C00">CCF-A</span>)  
  🏆<span style="color:#B00C00">ACM SIGSOFT Distinguished Paper Award</span>  
- `ICSE'22` **MVD: Memory-Related Vulnerability Detection Based on Flow-Sensitive Graph Neural Networks**. <a class="media" href="" target="_blank"></a>   
  Sicong Cao, Xiaobing Sun, <span style="color:blue">Lili Bo</span>, Rongxin Wu, Bin Li, and Chuanqi Tao.  
  In *Proceedings of the 44th IEEE/ACM International Conference on Software Engineering (ICSE)*, 2022. (<span style="color:#B00C00">CCF-A</span>)

- `QRS'22` **A Comprehensive Analysis of NVD Concurrency Vulnerabilities**. <a class="media" href="" target="_blank"></a>   
  <span style="color:blue">Lili Bo</span>, Xing Meng, Xiaobing Sun, Jingli Xia, and Xiaoxue Wu  
  In *Proceedings of the 29th IEEE International Conference on Software Quality, Reliability and Security (QRS)*, 2022, 9-18.  
- `ESEC/FSE'22` **KVS: A Tool for Knowledge-Driven Vulnerability Searching**. <a class="media" href="" target="_blank"></a>   
  Xingqi Cheng, Xiaobing Sun, <span style="color:blue">Lili Bo</span>, and Ying Wei  
  In *Proceedings of the 30th ACM Joint European Software Engineering Conference and Symposium on the Foundations of Software Engineering (ESEC/FSE)*, 2022, 1731-1735.  
- `ICSE'23` **Improving Java Deserialization Gadget Chain Mining via Overriding-Guided Object Generation**. <a class="media" href="" target="_blank"></a>   
  Sicong Cao, Xiaobing Sun, Xiaoxue Wu, <span style="color:blue">Lili Bo</span>, Bin Li, Rongxin Wu, Wei Liu, Biao He, Yu Ouyang, and Jiajia Li  
  In *Proceedings of the 45th IEEE/ACM International Conference on Software Engineering (ICSE)*, 2023. (<span style="color:#B00C00">CCF-A</span>)  
- `S&P'23` **ODDFuzz: Discovering Java Deserialization Vulnerabilities via Structure-Aware Directed Greybox Fuzzing**. <a class="media" href="" target="_blank"></a>   
  Sicong Cao, Biao He, Xiaobing Sun, Yu Ouyang, Chao Zhang, Xiaoxue Wu, Ting Su, <span style="color:blue">Lili Bo</span>, Bin Li, Chuanlei Ma, Jiajia Li, and Tao Wei  
  In *Proceedings of the 44th IEEE Symposium on Security and Privacy (S&P)*, 2023. (<span style="color:#B00C00">CCF-A</span>)  

## Journal
- `JSS'27` **Defending against Black-Box Adversarial Identifier-Renaming Attacks on Pre-Trained Code Models**. <a class="media" href="" target="_blank"></a>   
  <span style="color:blue">Lili Bo</span>, Jingying Li, Yufei Hu, Xiangyue Liu, Ying Wei, Xiaobing Sun, and Xiaolin Ju.  
  In *Journal of Systems and Software*, 244: 113071, 2027. (<span style="color:#B00C00">CCF-B</span>)  
- `IJSEKE'26` **TemCon: An Approach to Fixing Concurrency Bugs by Extracting Templates**. <a class="media" href="" target="_blank"></a>   
  <span style="color:blue">Lili Bo</span>, Guofeng Zhang, Yanchi Yuan, Mohammad Mahafuj Rahman, M. D. Shahnewaz Sakib, and Yun Yang.  
  In *International Journal of Software Engineering and Knowledge Engineering*, 36(4): 549-566, 2026.  
- `EMSE'26` **AdvGen-X: Transferability Driven Adversarial Example Generation for Pre-Trained Models of Code**. <a class="media" href="" target="_blank"></a>   
  Xiangyue Liu, Xinwei Liu, Xiaobing Sun, <span style="color:blue">Lili Bo</span>, Bin Li, Xiaoxue Wu, Sicong Cao, and Yufei Hu.  
  In *Empirical Software Engineering*, 31(5): 121, 2026.  
- `JSEP'24` **Software Bug Localization Based on Optimized and Ensembled Deep Learning Models**. <a class="media" href="" target="_blank"></a>   
  Waqas Ali, <span style="color:blue">Lili Bo</span>, Xiaobing Sun, Xiaoxue Wu, Aakash Ali, and Ying Wei.  
  In *Journal of Software: Evolution and Process*, 36(8), 2024.  
- `Frontiers of Computer Science'23` **VulLoc: Vulnerability Localization Based on Inducing Commits and Fixing Commits**. <a class="media" href="" target="_blank"></a>   
  <span style="color:blue">Lili Bo</span>, Yue Li, Xiaobing Sun, Xiaoxue Wu, and Bin Li.  
  In *Frontiers of Computer Science*, 17(3), 2023.  
- `电子学报'23` **文件信息增强的方法级软件缺陷定位**. <a class="media" href="" target="_blank"></a>   
  <span style="color:blue">薄莉莉</span>, 孙小兵, 李斌, 朱程.  
  In *电子学报*, 51(03): 613-621, 2023. (<span style="color:#B00C00">中文 CCF-A</span>)  

- `CSUR'26` **A Systematic Literature Review on Explainability for ML/DL-based Software Engineering**. <a class="media" href="" target="_blank"></a>   
  Sicong Cao, Xiaobing Sun, Ratnadira Widyasari, David Lo, Xiaoxue Wu, <span style="color:blue">Lili Bo</span>, Jiale Zhang, Bin Li, Wei Liu, Di Wu, and Yixin Chen  
  In *ACM Computing Surveys*, 58(4): 95:1-95:34, 2026.  
- `JSEP'25` **Evaluating the Test Adequacy of Benchmarks for LLMs on Code Generation**. <a class="media" href="" target="_blank"></a>   
  Xiangyue Liu, Xiaobing Sun, <span style="color:blue">Lili Bo</span>, Yufei Hu, Xinwei Liu, and Zhenlei Ye  
  In *Journal of Software: Evolution and Process*, 37(7), 2025.  
- `TDSC'25` **HgtJIT: Just-in-Time Vulnerability Detection Based on Heterogeneous Graph Transformer**. <a class="media" href="" target="_blank"></a>   
  Xiaobing Sun, Mingxuan Zhou, Sicong Cao, Xiaoxue Wu, <span style="color:blue">Lili Bo</span>, Di Wu, Bin Li, and Yang Xiang  
  In *IEEE Transactions on Dependable and Secure Computing*, 22(6): 6522-6538, 2025.  
- `TSC'25` **KG4VA: Constructing Vulnerability Knowledge Graph for Software Vulnerability Assessment**. <a class="media" href="" target="_blank"></a>   
  Zhenlei Ye, Xiaobing Sun, <span style="color:blue">Lili Bo</span>, Sicong Cao, Xiaoxue Ren, Lianyong Qi, and Jiale Zhang  
  In *IEEE Transactions on Services Computing*, 18(6): 3932-3945, 2025.  
- `TSE'25` **Misactivation-Aware Stealthy Backdoor Attacks on Neural Code Understanding Models**. <a class="media" href="" target="_blank"></a>   
  Xiaobing Sun, Yiran Xiao, <span style="color:blue">Lili Bo</span>, Weisong Sun, Xiangyue Liu, Bin Li, and Jiale Zhang  
  In *IEEE Transactions on Software Engineering*, 51(12): 3395-3415, 2025. (<span style="color:#B00C00">CCF-A</span>)  
- `ASEJ'26` **PIONEER: Improving the Robustness of Student Models when Compressing Pre-Trained Models of Code**. <a class="media" href="" target="_blank"></a>   
  Xiangyue Liu, Xinwei Liu, <span style="color:blue">Lili Bo</span>, Xiaoxue Wu, Yun Yang, Xiaobing Sun, and Feng Zhou  
  In *Automated Software Engineering*, 33: 11, 2026.  
- `SCP'24` **TDFix: A Lightweight Tool for Fixing Deadlocks Based on Templates**. <a class="media" href="" target="_blank"></a>   
  Wangjie Ji, <span style="color:blue">Lili Bo</span>, Yanchi Yuan, and Xiaobing Sun  
  In *Science of Computer Programming*, 2024.  
- `小型微型计算机系统'24` **一种并发漏洞主题建模与分析方法**. <a class="media" href="" target="_blank"></a>   
  <span style="color:blue">薄莉莉</span>, 胡宇飞, 刘静, 等  
  In *小型微型计算机系统*, 1-8, 2024.  
- `TOSEM'23` **Learning to Detect Memory-Related Vulnerabilities**. <a class="media" href="" target="_blank"></a>   
  Sicong Cao, Xiaobing Sun, <span style="color:blue">Lili Bo</span>, Rongxin Wu, Bin Li, Xiaoxue Wu, Chuanqi Tao, and Tao Zhang  
  In *ACM Transactions on Software Engineering and Methodology*, 2023. (<span style="color:#B00C00">CCF-A</span>)  
- `JSS'23` **Automatic Software Vulnerability Assessment by Extracting Vulnerability Elements**. <a class="media" href="" target="_blank"></a>   
  Xiaobing Sun, Zhenlei Ye, <span style="color:blue">Lili Bo</span>, Xiaoxue Wu, Ying Wei, Tao Zhang, and Bin Li  
  In *Journal of Systems and Software*, 2023.  
- `EURASIP'23` **VulRep: Vulnerability Repair Based on Inducing Commits and Fixing Commits**. <a class="media" href="" target="_blank"></a>   
  Ying Wei, <span style="color:blue">Lili Bo</span>, Xiaoxue Wu, Yue Li, Zhenlei Ye, Xiaobing Sun, and Bin Li  
  In *EURASIP Journal on Wireless Communications and Networking*, 2023(1): 34, 2023.  
- `ESWA'23` **Automated Software Bug Localization Enabled by Meta-heuristic-based Convolutional Neural Network and Improved Deep Neural Network**. <a class="media" href="" target="_blank"></a>   
  Waqas Ali, <span style="color:blue">Lili Bo</span>, Xiaobing Sun, Xiaoxue Wu, Saifullah Memon, and Saima  
  In *Expert Systems with Applications*, 232: 1-20, 2023.  
- `IST'23` **Automated Event Extraction of CVE Descriptions**. <a class="media" href="" target="_blank"></a>   
  Ying Wei, <span style="color:blue">Lili Bo</span>, Xiaobing Sun, Bin Li, Tao Zhang, and Chuanqi Tao  
  In *Information and Software Technology*, 158: 107178, 2023.  
- `小型微型计算机系统'23` **Patch-Locator：一种基于排序学习的开源软件漏洞补丁定位方法**. <a class="media" href="" target="_blank"></a>   
  杨云帆, <span style="color:blue">薄莉莉</span>, 魏颖, 等  
  In *小型微型计算机系统*, 1-12, 2023.  
- `JSEP'24` **Automatic Software Vulnerability Classification by Extracting Vulnerability Triggers**. <a class="media" href="" target="_blank"></a>   
  Xiaobing Sun, Lili Li, <span style="color:blue">Lili Bo</span>, Xiaoxue Wu, Ying Wei, and Bin Li  
  In *Journal of Software: Evolution and Process*, 2024.  
- `ASEJ'22` **Towards the Identification of Bug Entities and Relations in Bug Reports**. <a class="media" href="" target="_blank"></a>   
  Bin Li, Ying Wei, Xiaobing Sun, <span style="color:blue">Lili Bo</span>, Dingshan Chen, and Chuanqi Tao  
  In *Automated Software Engineering*, 29(1): 24, 2022.  
- `EMSE'22` **SPVF: Security Property Assisted Vulnerability Fixing via Attention-based Models**. <a class="media" href="" target="_blank"></a>   
  Zhou Zhou, <span style="color:blue">Lili Bo</span>, Xiaoxue Wu, Xiaobing Sun, Tao Zhang, Bin Li, Jiale Zhang, and Sicong Cao  
  In *Empirical Software Engineering*, 27(7): 171, 2022.  
- `IET Software'22` **An Approach of Method-Level Bug Localization**. <a class="media" href="" target="_blank"></a>   
  Zhen Ni, <span style="color:blue">Lili Bo</span>, Bin Li, Tianhao Chen, Xiaobing Sun, and Xiaoxue Wu  
  In *IET Software*, 16(4): 422-437, 2022.  
- `CJE'21` **Are Similar Bugs Fixed with Similar Change Operations? An Empirical Study**. <a class="media" href="" target="_blank"></a>   
  Bo Lili, Xuanrui Zhu, Xiaobing Sun, Zhen Ni, and Bin Li  
  In *Chinese Journal of Electronics*, 30(1): 55-63, 2021.  


# 🎖 Honors and Awards
- <span style="color:#B00C00">Yangzhou University "Qinglan Project" (青蓝工程)</span> young teacher training program
- Second Prize, CCF ChinaSoft Teaching Case Competition
- Second Prize, CCF ChinaSoft Prototype Research Tool Competition
- Supervised students won 2 provincial second prizes in the Innovation and Entrepreneurship Training Program
- Supervised students won 2 national third prizes in the "China Software Cup"
- Supervised students won 1 national third prize in the National Undergraduate Mathematical Contest in Modeling


# 📖 Educations
- *2023.06 - Present*, Visiting Scholar, Singapore Management University, Singapore.
- *2020.10 - 2022.10*, Postdoctoral Researcher, School of Software, Yangzhou University, Yangzhou.
- *2015.09 - 2019.06*, Ph.D in Computer Software and Theory, China University of Mining and Technology, Xuzhou.
- *2013.09 - 2015.06*, M.Eng in Computer Technology, Qufu Normal University, Qufu.
- *2009.09 - 2013.07*, B.Sc in Computer Science and Technology, Qufu Normal University, Qufu.


# 👨‍💻 Services
## Professional Services
- Member of the China Computer Federation (CCF)
- PC Member, IEEE International Conference on Software Quality, Reliability and Security (QRS)
- Session Chair, IEEE International Conference on Software Analysis, Evolution and Reengineering (SANER)
- Reviewer for CCPE, TR, TJSC, and Journal of Electronics (电子学报)

## Research Group
- Member of the Software and Security Research Group (RISS), Yangzhou University: [http://riss.yzu.edu.cn/](http://riss.yzu.edu.cn/)


# 📫 Contact
- Email: lilibo@yzu.edu.cn
- Office: N505, Xuexing Building, Yangzijin Campus, Yangzhou University
- Faculty profile: [https://teacher.yzu.edu.cn/BLL/en/index.htm](https://teacher.yzu.edu.cn/BLL/en/index.htm)


