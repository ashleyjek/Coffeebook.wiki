### Sample State 



{
       users:{
            1:{
                id: 1,
                email: "email@email.com",
                firstName: 'test',
                lastName: 'test',
                aboutMe: 'bio',
                birthday: '1994-05-26',
                gender: 'female'
       }
       posts:{
            1:{
                id: 1,
                authorId: 1,
                body: 'sample text'
            },
            2:{
                id: 2,
                authorId:1,
                body: 'sample text'
            }
        }

        comments:{
            1:{
                id: 1,
                authorId: 1,
                postId: 1, 
                parentCommentId: undefined,
                body: 'sample text'
            },
            2:{
                id: 2,
                authorId: 2,
                postId: 2,
                parentCommentId: 1,
                body: 'sample text'
            }
        }
}