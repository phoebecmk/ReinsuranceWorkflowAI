# ReinsuranceWorkflowAI - Set Up Instructions


Agent Setup
When you create an agent, you'll be prompted to enter the following information
1) Name: you can name the AI yourself
2) Description: you can give it a simple description of your own. this doesn't affect the functionality of the agent.
3) instructions: in the Zip file sent out by Samson, open "Instruction box_v16" and paste everything in the file into the instruction box.
4) knowledge base: in the Zip file sent out by Samson, drop the following files into knowledge base
i) Developer_Instruction_v16
ii) Example1_QS_Meta
iii) example2_UmbrellaXoL_Meta
5) capabilities: select ability to create document, and ability to create images

Click create agent and you can now test the agent out within your company system. Please make sure to use Thinking model (eg, Chatgpt thinking model 5.2 or above) when you use the agent.

Agent Testing
We suggest that you start testing with the test files we provided.

For example,
1) From the Zip file provided by Samson, drop "test1_UmbrellaXoL_2024.xlsx" and "test1_UmbrellaXoL_2025.xlsx" into the ai agent chatbox
2) copy in the following prompt:
Compare these two submissions and flag any inconsistencies that could impact pricing or indicate data issues:
Prior year submission ("test1_UmbrellaXoL_2024.xlsx") vs current year submission ("test1_UmbrellaXoL_2025.xlsx")
3) you can check the json file produced by your agent to the sample result in the Zip file "result_test1_UmbrellaXoL"
