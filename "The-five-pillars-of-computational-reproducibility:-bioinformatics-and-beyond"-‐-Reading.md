# Objective
Here I will be reflecting on what I've learn from a paper on computational reproducibility. The paper is linked [here](https://doi.org/10.1093/bib/bbad375).

# Notes
- Computational reproducibility is difficult to achieve in practicality
- Reproducibility is only one part of producing reliable results
- Irreproducibility has many ramifications

- Below are the recommendations for enhancing computational reproducible computational research:
1. end-to-end automated process 
    * Formalize code from raw data to generating outputs
    * Code and data need to be linked - code is aware of location of data and how to retrieve
    * Caveat: manual data cleaning is sometimes unavoidable.
2. Literate programming
    * Combines chunks of analytical code with human-readable text
    * There have been multiple type types of notebook type interfaces that incorporate R chunks such as 'R Markdown', 'Jupyter' and 'Quarto'.
3. Code version control and persistent sharing
    * Sharing code is standard practice for reproducibility and transparency. Required for specialized journals. 
    * Version control system tracks changes made to files that are stored in a repository. 
    * Many benefits to data transparency
4. Compute environment control
    * Bioinformatics software often undergo updates to patch bugs and add new features which can potentially affect results
    * Thus it is important to note program version
    * Running old versions of programs to replicate things might be difficult, but that is resolved by using virtual machines. Containers are lighter versions of virtual machines that can help with speed of the system.
5. Persistent data sharing
    * Data sharing is very important for reproducibility. Also provision of raw data allows us to catch errors if they exist.
    * That is what gave rise to publicly available repositories.
    * Data repositories also acts a additional backup incase of data loss.

6. Documentation
    * Methods of papers should be detailed enough so that others can reproduce results
    * Also methods should be as clear as possible to reduce complexity of reproducing results
7. Continuous validation
    * Regular code testing is needed especially when updating code or data.
    * Code should be corrected if it fails validation.


# Conclusion