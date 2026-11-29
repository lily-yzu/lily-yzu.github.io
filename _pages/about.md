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

I am an associate professor and supervisor of master's students at the School of Information Engineering (Artificial Intelligence College), [Yangzhou University](https://www.yzu.edu.cn/), where I have been on the faculty since 2019. I received my Ph.D. in Computer Software and Theory from the China University of Mining and Technology in 2019, completed my postdoctoral training in Software Engineering at Yangzhou University in 2022, and was a visiting scholar at Singapore Management University in 2023. I am a member of the China Computer Federation (CCF) and currently serve as the secretary of the fifth Party branch of the college. My research focuses on software vulnerability analysis and diagnosis, software fault localization and repair, intelligent software engineering, and code knowledge graphs. I am also a member of the Software and Security Research Group ([RISS](http://riss.yzu.edu.cn/)). Students interested in software engineering and security are welcome to join us.

# 📚 Research Interest
My research lies in software engineering and software security. I have published over 20 papers at international conferences and journals such as ICSE, S&P, ASE, QRS, SANER, ESE, JSS, IST, JSEP, and Frontiers of Computer Science. Currently, I focus on the following topics:
- Software Vulnerability Analysis and Diagnosis: vulnerability localization, classification, assessment, and repair
- Software Fault Localization and Repair: template-based repair, concurrency bug and deadlock fixing
- Intelligent Software Engineering: large language models for bug report quality assessment and automated program repair
- Code Knowledge Graphs and Software Data Analysis

# 🔥 News
- <span style="color:#B00C00">[*2026*]</span> &nbsp;🎉 Several papers published in **JSS**, **Automated Software Engineering**, **Empirical Software Engineering**, and **International Journal of Software Engineering and Knowledge Engineering**!
- <span style="color:#B00C00">[*2024*]</span> &nbsp;🎉 Our paper **ChatBR** was published at **ASE 2024**!
- <span style="color:#B00C00">[*2024*]</span> &nbsp;🎉 Our paper on knowledge-enhanced LLM-based bug fixing was published at **QRS 2024**!
- <span style="color:#B00C00">[*2023*]</span> &nbsp;🎉 Our paper **TemLock** was published at **SANER 2023**!
- <span style="color:#B00C00">[*2022*]</span> &nbsp;🎉 Selected as a Yangzhou University "Qinglan Project" young teacher!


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
- `电子学报'22` **文件信息增强的方法级软件缺陷定位**. <a class="media" href="" target="_blank"></a>   
  <span style="color:blue">薄莉莉</span>, 孙小兵, 李斌, 朱程.  
  In *电子学报*, 2022. (<span style="color:#B00C00">中文 CCF-A</span>)  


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
