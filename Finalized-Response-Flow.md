AI Assistant – Finalized Response Flow
The AI Assistant acts as the chatbot layer of the platform, focused on helping users interact with existing backend systems rather than generating standalone answers.

Data Usage and Storage
> Vector storage is used for:
  > > User-uploaded data
  > > Galaxy workflow execution output files
  > > Platform-related information and documentation

> Redis is for storing temporary api response

> MongoDB is for persistant storage of users history chat history and memory layer of the agent.

> Integrated with the platform’s backend services to retrieve summaries of graphs using graph ideas as well:
  > > Graph summaries from annotation backends.

  > > Generated hypothesis summaries from hypothesis-generation backends.