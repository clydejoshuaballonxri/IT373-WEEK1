# IT373 Week 1 Setup Reflection
## Challenges Faced and How I Solved Them

Setting up the Django environment for IT373 Week 1 came with several challenges that gave me valuable insights into web development practices.

**Virtual Environment Setup:**
One of the first hurdles I faced was activating the virtual environment correctly. I needed to make sure Django was installed within the isolated environment and not on my global system. This was resolved by carefully using the python -m venv .venv command and making sure the environment was activated before installing any dependencies.

**Understanding Template Inheritance:**
I initially found Django’s template inheritance confusing, especially how {% block %} tags worked and how child templates could replace parent sections. After experimenting and reviewing my professor’s guidance, I realized that inheritance provides a structure where child templates can modify certain areas while keeping the main layout consistent.

**RL Routing Issues:**
Working with URL patterns was another challenge. At first, I had duplicate paths and incorrect configurations, which caused errors. Debugging this process showed me the importance of giving each URL a unique name and correctly importing the necessary modules.

**Using Git for Project Management:**
Version control was also something I had to learn. Setting up Git properly meant figuring out workflows suitable for web projects, along with making sure files like virtual environments were excluded using a .gitignore.

Overall, these challenges improved my troubleshooting skills and gave me hands-on experience with Django’s Model-View-Template (MVT) structure.