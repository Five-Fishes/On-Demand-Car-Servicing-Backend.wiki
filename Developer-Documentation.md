This page is for developers to keep project internals and share knowledges with the rest of the team

# GraphQL
## Relationship between document/table
To resolve the details data object for Foreign Key before return response
### Model
The field is having a ref to the Model
```
senderID: {
   type: Schema.Types.ObjectId,
   ref: "User"
},
```
### TypeDefs
Define the field needed
```
type MessageSender {
  id: ID!
  type: String!
  firstName: String!
  lastName: String!
}
```
[Youtube Reference](https://www.youtube.com/watch?v=bgq7FRSPDpI&list=PL55RiY5tL51rG1x02Yyj93iypUuHYXcB_&index=7)
