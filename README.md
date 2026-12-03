# VideoGeni
Content here creates the final project assigned in Fall of 2026 for JHU course EN.535.743.

This project builds upon the ContentGeni application, using Google APIs or similar tools to automate video creation. Leverage the skills gained from Module 14 to create a web application, VideoGeni, that accepts a Mechanical Engineering-related keyword and generates a short, educational video. 
  
## Project Overview
  Your task is to design and deploy a web application that generates a short video based on a Mechanical Engineering keyword. The video will consist of a series of slides, including:
  
  * Introduction slide.
  * Nine content slides (three topics, three slides per topic).
  * Conclusion slide.
  Each slide must be an image with subtitles. The content must include at least three short points (e.g., one sentence) for each topic.
  
## Development Guidelines
  ### Setup and Tools:
  Follow a setup similar to the Module 14, Lecture B experiment. There may be updates to the relevant code/APIs/SDKs; use your preferred AI service and/or the current documentation. 
  Use Google APIs such as Vertex AI to create the application. There may be updates to the relevant code/APIs/SDKs; use your preferred AI service and/or the current documentation. 
  If necessary, improve the deployment speed by using Google Kubernetes Engine (GKE)Links to an external site. for video rendering instead of relying on the default Google Cloud Services (GCS) setup (highly recommended).
  ### Restrictions:
  Do NOT use ML frameworks/models like TensorFlow, PyTorch, or HuggingFace. Focus exclusively on API-based development. There may be updates to the relevant code/APIs/SDKs; use your preferred AI service and/or the current documentation. 
  No need to enforce keyword validation to ensure the keyword is Mechanical Engineering-related.
  ### Flexibility:
  While Google Cloud is recommended (with a $300 free credit), you may use other platforms (AWS, Microsoft Azure, etc.) or third-party APIs (e.g., Pixabay, OpenAI).
  Incorporate creative solutions for generating slides and videos as long as they comply with the outlined restrictions.
  ### Deployment Notes:
  Expect slower performance (e.g., 15+ minutes for video creation) when using GCS due to limited CPU power and resource management practices.
  Consider cluster management tools like GKE or alternatives from other cloud providers for faster and more robust deployment.
## Deliverables
  * Service URL: Provide the live URL of your deployed web application.
  * Example Video: Submit a sample video created by your application.
  * Private GitHub Repository: Share a private repository with your instructor at  mrafiei1.535743.jhu@gmail.com.
  For guidance, refer to How to Share a Private GitHub RepoLinks to an external site..
  * Written Responses (Submit via Canvas): Answer the following questions, each in a minimum of 5 lines (one paragraph – no programming is needed):
    * Why is it recommended to use a private GitHub repo for our application?
    * What are the security concerns of your web application?
    * How can one address the security concerns of such web applications?
    * What changes might you have in the code if we also need to identify and tag all the objects in each slide?
    * What changes might you have if we want to force the web application to ensure the keyword is Mechanical Engineering-related?
    * What challenges might you face using a previously trained PyTorch or TensorFlow model instead of APIs?
    * How would you address the challenges of using a previously trained PyTorch or TensorFlow model instead of APIs?
    * What are quantizations and pruning in ML models for web development? (Search online or consult language models.)
    * What is prompt engineering? (Search online.)
    * How would you improve the prompts used in this project?
    * How can you make the text generation API used in this project more creative instead of deterministic?
    * How can you make this application more robust, error-free, and industrial-level?
    * What ethical concerns might you have regarding such web applications, and how would you address them?
    * **(Scenario):** You developed a Machine Learning as a Service (MLaaS) model for disease diagnosis in biomechanical and medical fields. The model is highly accurate but costly to develop and train. Regulatory constraints like HIPAA, IRB, and patient privacy acts prohibit the client from sharing data (e.g., medical images, patient records) with you or third-party clouds. What solutions would you propose to provide such a service securely to the client?
## Evaluation Criteria
1. Correctness: Proper implementation of API setups, installations, and application components.
2. Deployment: Successful deployment of the web application.
3. Clarity: Clear, well-organized responses to all questions.
   
