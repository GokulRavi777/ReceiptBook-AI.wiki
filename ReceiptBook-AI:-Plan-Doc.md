<html>
<body>
<!--StartFragment--><h1><span>ReceiptBooks AI</span></h1><h3><span>A Guardrailed AI Accounting Copilot for Small Businesses</span></h3><p><strong><span>Subject:</span></strong><span> CB4603 – Financial Accounting and Business Analytics</span><br><strong><span>Project Type:</span></strong><span> Project-Based Learning (PBL)</span><br><strong><span>Department:</span></strong><span> Computer Science and Business Systems</span><br><strong><span>Team:</span></strong></p><ul><li><p><span>Gokul R</span></p></li><li><p><span>Sairam S</span></p></li></ul><div><hr></div><h2><span>1. Overview</span></h2><p><span>ReceiptBooks AI is an AI-assisted financial accounting system designed to simplify bookkeeping and financial decision-making for small businesses.</span></p><p><span>The system converts unstructured financial inputs, such as bank and UPI transaction records, plain-language expense descriptions and receipt information, into structured, validated double-entry accounting records.</span></p><p><span>Beyond bookkeeping, ReceiptBooks AI maintains accounting records, performs financial reconciliation, generates financial statements, analyses business performance and provides analytical insights through interactive dashboards.</span></p><p><span>The central design principle is:</span></p><blockquote><p><span>AI proposes. Accounting rules validate. Human approval resolves uncertainty.</span></p></blockquote><p><span>AI-generated accounting entries are never directly posted to the ledger. Every proposed entry must pass deterministic accounting validation before posting. Invalid, ambiguous or low-confidence transactions are directed to a human approval workflow.</span></p><h2><span>2. Problem Statement</span></h2><p><span>Small businesses frequently manage financial transactions through spreadsheets, paper receipts, bank statements and manually maintained records.</span></p><p><span>This creates several operational and accounting challenges:</span></p><ul><li><p><span>Manual transaction recording consumes time.</span></p></li><li><p><span>Expenses may be incorrectly classified.</span></p></li><li><p><span>Double-entry bookkeeping is difficult for non-accounting users.</span></p></li><li><p><span>Financial records become inconsistent or incomplete.</span></p></li><li><p><span>Duplicate transactions may go unnoticed.</span></p></li><li><p><span>Preparing financial statements requires additional effort.</span></p></li><li><p><span>Business owners lack timely visibility into cash position and profitability.</span></p></li><li><p><span>Financial planning and forecasting are often performed without structured historical data.</span></p></li></ul><p><span>Existing accounting software can provide comprehensive financial management capabilities, but its complexity may be unsuitable for users who require a simpler transaction-to-accounting workflow.</span></p><p><span>ReceiptBooks AI addresses this problem by combining AI-assisted financial interpretation with deterministic accounting controls and business analytics.</span></p><h2><span>3. Proposed Solution</span></h2><p><span>ReceiptBooks AI provides an integrated workflow for:</span></p><ol start="1"><li><p><span>Financial transaction ingestion.</span></p></li><li><p><span>Data extraction and normalization.</span></p></li><li><p><span>AI-assisted transaction interpretation.</span></p></li><li><p><span>Account categorization.</span></p></li><li><p><span>Double-entry journal generation.</span></p></li><li><p><span>Deterministic accounting validation.</span></p></li><li><p><span>Human approval for uncertain transactions.</span></p></li><li><p><span>General ledger maintenance.</span></p></li><li><p><span>Bank and transaction reconciliation.</span></p></li><li><p><span>Financial statement generation.</span></p></li><li><p><span>Financial performance analysis.</span></p></li><li><p><span>Forecasting and business decision support.</span></p></li></ol><p><span>The system is designed around a simulated business called </span><strong><span>Brew &amp; Bites Café</span></strong><span>, which serves as the primary demonstration environment.</span></p><p><span>All simulated records and model outputs will be explicitly identified as simulated.</span></p><h2><span>4. Core Architecture</span></h2><pre><code><span>              FINANCIAL INPUTS
                     |
          +----------+----------+
          |          |          |
       Bank/UPI    Text      Receipts
       Statements  Inputs    (Optional)
          |          |          |
          +----------+----------+
                     |
                     v
           INGESTION &amp; NORMALIZATION
                     |
                     v
          AI TRANSACTION INTERPRETATION
                     |
                     v
             JOURNAL PROPOSAL
                     |
                     v
           DETERMINISTIC RULES ENGINE
                     |
              +------+------+
              |             |
           Valid        Invalid /
              |         Uncertain
              |             |
              v             v
          Confidence    HUMAN APPROVAL
          Evaluation       QUEUE
              |             |
              +------+------+
                     |
                     v
             ACCOUNTING LEDGER
                     |
          +----------+----------+
          |          |          |
       Journal    Ledger    Trial Balance
          |          |          |
          +----------+----------+
                     |
                     v
             FINANCIAL REPORTS
                     |
          +----------+----------+
          |          |          |
        P&amp;L       Balance    Cash Flow
                   Sheet
                     |
                     v
              ANALYTICS ENGINE
                     |
          +----------+----------+
          |          |          |
        Ratios   Forecasting  Variance
                              Analysis
                     |
                     v
             BUSINESS DASHBOARD</span></code></pre><h2><span>5. Core Functional Modules</span></h2>
Module | Responsibility
-- | --
Financial Input Management | Accept and normalize financial inputs
Transaction Ingestion | Extract structured transaction information
AI Interpretation | Propose transaction classifications and journal entries
Rules Engine | Validate accounting rules and financial consistency
Approval Management | Handle uncertain and invalid proposals
Accounting Engine | Maintain journal entries and ledger records
Reconciliation | Compare financial records against imported statements
Financial Reporting | Generate financial statements
Analytics Engine | Calculate ratios, variances and forecasts
Audit System | Maintain traceable records of system changes
AskBooks | Answer questions using verified accounting data
Business Case Analysis | Evaluate product economics and financial feasibility

<p><span>The implementation will also consider the practical experiments and course outcomes specified in the official syllabus.</span></p><h2><span>10. Project Development Approach</span></h2><p><span>Development will follow an incremental implementation strategy:</span></p><ol start="1"><li><p><span>Project foundation and database.</span></p></li><li><p><span>Financial input ingestion.</span></p></li><li><p><span>Transaction interpretation.</span></p></li><li><p><span>Accounting rules engine.</span></p></li><li><p><span>Journal posting and ledger.</span></p></li><li><p><span>Approval and audit workflows.</span></p></li><li><p><span>Reconciliation and financial reporting.</span></p></li><li><p><span>Financial analytics.</span></p></li><li><p><span>Dashboard and natural-language financial queries.</span></p></li><li><p><span>Testing, evaluation and final demonstration.</span></p></li></ol><p><span>Each phase must have measurable acceptance criteria before proceeding.</span></p><h2><span>11. Expected Deliverables</span></h2><ul><li><p><span>Working ReceiptBooks AI prototype.</span></p></li><li><p><span>Financial transaction ingestion workflow.</span></p></li><li><p><span>Double-entry accounting engine.</span></p></li><li><p><span>General ledger and trial balance.</span></p></li><li><p><span>Deterministic accounting validation.</span></p></li><li><p><span>Human approval workflow.</span></p></li><li><p><span>Financial statement generation.</span></p></li><li><p><span>Reconciliation and audit capabilities.</span></p></li><li><p><span>Financial analytics dashboard.</span></p></li><li><p><span>Forecasting and variance analysis.</span></p></li><li><p><span>Automated test suite.</span></p></li><li><p><span>Project documentation.</span></p></li><li><p><span>Academic report and presentation.</span></p></li><li><p><span>Demonstration video.</span></p></li></ul><h2><span>12. Scope Limitations</span></h2><p><span>The initial prototype will not attempt to implement:</span></p><ul><li><p><span>Complete payroll management.</span></p></li><li><p><span>Full inventory management.</span></p></li><li><p><span>Statutory GST return filing.</span></p></li><li><p><span>Live payment processing.</span></p></li><li><p><span>Production-grade banking integrations.</span></p></li><li><p><span>Production-grade security and regulatory compliance.</span></p></li></ul><p><span>These are potential future extensions, not MVP requirements.</span></p><h2><span>13. Documentation Navigation</span></h2><p><span>Explore the wiki for detailed documentation:</span></p><ul><li><p><span>[[Problem Statement]]</span></p></li><li><p><span>[[Objectives and Scope]]</span></p></li><li><p><span>[[Academic Syllabus Mapping]]</span></p></li><li><p><span>[[Functional Requirements]]</span></p></li><li><p><span>[[System Architecture]]</span></p></li><li><p><span>[[Accounting Engine]]</span></p></li><li><p><span>[[AI and Guardrails]]</span></p></li><li><p><span>[[Database Design]]</span></p></li><li><p><span>[[Financial Analytics]]</span></p></li><li><p><span>[[Technology Stack]]</span></p></li><li><p><span>[[Implementation Roadmap]]</span></p></li><li><p><span>[[Testing and Evaluation]]</span></p></li><li><p><span>[[Demo Guide]]</span></p></li><li><p><span>[[Limitations and Future Scope]]</span></p></li><li><p><span>[[References]]</span></p></li></ul><div><hr></div><p><strong><span>Project:</span></strong><span> ReceiptBooks AI</span><br><strong><span>Course:</span></strong><span> CB4603 – Financial Accounting and Business Analytics</span><br><strong><span>Documentation Status:</span></strong><span> Initial project documentation</span></p><!--EndFragment-->
</body>
</html>