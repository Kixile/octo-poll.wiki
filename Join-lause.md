CREATE OR REPLACE VIEW user_questions AS 

 SELECT questions.questions_id,

    questions.question,

    questions.description,

    questions.multioption,

    questions.other,

    users.email

   FROM questions

     JOIN users ON questions.users_id = users.users_id;