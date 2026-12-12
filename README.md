# GATES

**GATES: Joint Admission and Granularity Scheduling for Budgeted Typed Context Exposure in LLM Runtimes**  
Accepted to the Main Technical Track of AAAI-27.

Zeyang Lin¹, Liping Zheng¹, Chulin Jiang¹, Gongwei Chen¹, Rongjie Fang², Zhenxi Song¹ (corresponding author)  
¹ Harbin Institute of Technology, Shenzhen · ² Huawei Technologies Ltd.

**Release status:** We are preparing the code and an extended version of the paper with technical appendices. Links to both will appear here.

## Overview

When documents, agent profiles, tool schemas, skills, and memories compete for the same token budget, which ones should an LLM see, and in how much detail? GATES makes these two decisions jointly. Before model execution, it selects which objects to include and how much of each to expose, subject to a hard token budget and the representations available for each object type.

We evaluate GATES on **TACEBench** (Typed Admission and Context Exposure Benchmark), which has two tracks:

- **Homogeneous documents:** 16 LongBench datasets for evaluating context selection and granularity when all input objects are documents.
- **Heterogeneous runtime objects:** Coding, bargaining, and database workflows in which the context can include agent profiles, tool schemas, skills, and memories.
