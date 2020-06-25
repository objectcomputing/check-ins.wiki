# Welcome
## Check in's
## Task Workflow
![](https://github.com/oci-labs/check-ins/blob/develop/task%20workflow.png?raw=true)
## Architecture
![](https://user-images.githubusercontent.com/119564/85430172-65973280-b545-11ea-82a2-a97d94497573.png)
## Database Schema
```
CREATE TABLE checkins(
   id varchar PRIMARY KEY,
   teamMemberId varchar,
   pdlId varchar,
   checkInDate date,
   targetQtr varchar,
   targetYear varchar
);
```

## REST Endpoints
### Sample
- **GET**       `/sample/:brand`             -- See all samples
- **GET**       `/sample/:brand/:id`         -- See a single sample
- **GET**       `/sample/:brand/add`         -- See form to add a sample
- **POST**      `/sample/:brand`             -- Submit data to create a sample
- **POST**      `/sample/:brand/:id/save/`   -- Submit data to save a sample
- **GET**       `/sample/:brand/:id/edit`    -- See a form to edit a sample
- **PUT**       `/sample/:brand/:id`         -- Submit data from edit form
- **DELETE**    `/sample/:brand/:id`         -- Delete a sample