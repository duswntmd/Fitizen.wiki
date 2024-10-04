# Backend 
```java
📦java
 ┗ 📂com
 ┃ ┗ 📂sku
 ┃ ┃ ┗ 📂fitizen
 ┃ ┃ ┃ ┣ 📂confilg
 ┃ ┃ ┃ ┃ ┣ 📜SecurityConfig.java
 ┃ ┃ ┃ ┃ ┗ 📜WebSocketConfiguration.java
 ┃ ┃ ┃ ┣ 📂controller
 ┃ ┃ ┃ ┃ ┣ 📂Trainer
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ConsultationController.java
 ┃ ┃ ┃ ┃ ┃ ┗ 📜TrainerController.java
 ┃ ┃ ┃ ┃ ┣ 📂board
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BoardCommentController.java
 ┃ ┃ ┃ ┃ ┃ ┗ 📜BoardController.java
 ┃ ┃ ┃ ┃ ┣ 📂challenge
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ChallCommentController.java
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ChallengController.java
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ChallengeScheduler.java
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PaymentController.java
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ProofCommentController.java
 ┃ ┃ ┃ ┃ ┃ ┗ 📜ProofShotBoardController.java
 ┃ ┃ ┃ ┃ ┣ 📂placereview
 ┃ ┃ ┃ ┃ ┃ ┗ 📜ReviewController.java
 ┃ ┃ ┃ ┃ ┣ 📜ChatController.java
 ┃ ┃ ┃ ┃ ┣ 📜EmailController.java
 ┃ ┃ ┃ ┃ ┣ 📜IndexController.java
 ┃ ┃ ┃ ┃ ┣ 📜LoginController.java
 ┃ ┃ ┃ ┃ ┣ 📜QnaController.java
 ┃ ┃ ┃ ┃ ┣ 📜RegisterController.java
 ┃ ┃ ┃ ┃ ┗ 📜UserController.java
 ┃ ┃ ┃ ┣ 📂dao
 ┃ ┃ ┃ ┃ ┣ 📜UserDao.java
 ┃ ┃ ┃ ┃ ┗ 📜UserDaoImpl.java
 ┃ ┃ ┃ ┣ 📂domain
 ┃ ┃ ┃ ┃ ┣ 📂Trainer
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ConsultMessage.java
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Consultation.java
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Trainer.java
 ┃ ┃ ┃ ┃ ┣ 📂board
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Board.java
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BoardComment.java
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BoardFilesVO.java
 ┃ ┃ ┃ ┃ ┃ ┗ 📜BoardLike.java
 ┃ ┃ ┃ ┃ ┣ 📂challenge
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ChallCategory.java
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ChallComment.java
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Challenge.java
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Message.java
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Participation.java
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PhotoVerification.java
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ProofComment.java
 ┃ ┃ ┃ ┃ ┃ ┗ 📜ProofShotBoard.java
 ┃ ┃ ┃ ┃ ┣ 📂placereview
 ┃ ┃ ┃ ┃ ┃ ┣ 📜Place.java
 ┃ ┃ ┃ ┃ ┃ ┗ 📜Review.java
 ┃ ┃ ┃ ┃ ┣ 📜Payment.java
 ┃ ┃ ┃ ┃ ┣ 📜QNA.java
 ┃ ┃ ┃ ┃ ┣ 📜User.java
 ┃ ┃ ┃ ┃ ┗ 📜UserValidator.java
 ┃ ┃ ┃ ┣ 📂dto
 ┃ ┃ ┃ ┣ 📂handler
 ┃ ┃ ┃ ┃ ┣ 📜Base64Image.java
 ┃ ┃ ┃ ┃ ┗ 📜WebSocketHandler.java
 ┃ ┃ ┃ ┣ 📂interceptor
 ┃ ┃ ┃ ┃ ┗ 📜HttpHandshakeInterceptor.java
 ┃ ┃ ┃ ┣ 📂mapper
 ┃ ┃ ┃ ┃ ┣ 📂Trainer
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ConsultationMapper.java
 ┃ ┃ ┃ ┃ ┃ ┗ 📜TrainerMapper.java
 ┃ ┃ ┃ ┃ ┣ 📂board
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BoardCommentMapper.java
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BoardLikeMapper.java
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BoardMapper.java
 ┃ ┃ ┃ ┃ ┃ ┗ 📜FileMapper.java
 ┃ ┃ ┃ ┃ ┣ 📂challenge
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ChallCommentMapper.java
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ChallengeMapper.java
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ParticipationMapper.java
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ProofCommentMapper.java
 ┃ ┃ ┃ ┃ ┃ ┗ 📜ProofShotBoardMapper.java
 ┃ ┃ ┃ ┃ ┣ 📂placereview
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PlaceMapper.java
 ┃ ┃ ┃ ┃ ┃ ┗ 📜ReviewMapper.java
 ┃ ┃ ┃ ┃ ┣ 📜ChatMapper.java
 ┃ ┃ ┃ ┃ ┣ 📜PaymentMapper.java
 ┃ ┃ ┃ ┃ ┗ 📜QnaMapper.java
 ┃ ┃ ┃ ┣ 📂service
 ┃ ┃ ┃ ┃ ┣ 📂Trainer
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ConsultChatService.java
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ConsultationService.java
 ┃ ┃ ┃ ┃ ┃ ┗ 📜TrainerService.java
 ┃ ┃ ┃ ┃ ┣ 📂board
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BoardCommentService.java
 ┃ ┃ ┃ ┃ ┃ ┣ 📜BoardService.java
 ┃ ┃ ┃ ┃ ┃ ┣ 📜FileService.java
 ┃ ┃ ┃ ┃ ┃ ┗ 📜PageService.java
 ┃ ┃ ┃ ┃ ┣ 📂challenge
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ChallCommentService.java
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ChallengeService.java
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ParticipationService.java
 ┃ ┃ ┃ ┃ ┃ ┣ 📜ProofCommentService.java
 ┃ ┃ ┃ ┃ ┃ ┗ 📜ProofShotBoardService.java
 ┃ ┃ ┃ ┃ ┣ 📂placereview
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PlaceService.java
 ┃ ┃ ┃ ┃ ┃ ┣ 📜PlaceServiceImpl.java
 ┃ ┃ ┃ ┃ ┃ ┗ 📜ReviewService.java
 ┃ ┃ ┃ ┃ ┣ 📜ChatService.java
 ┃ ┃ ┃ ┃ ┣ 📜EmailService.java
 ┃ ┃ ┃ ┃ ┣ 📜PaymentService.java
 ┃ ┃ ┃ ┃ ┣ 📜QnaService.java
 ┃ ┃ ┃ ┃ ┣ 📜UserService.java
 ┃ ┃ ┃ ┃ ┗ 📜UserServiceImpl.java
 ┃ ┃ ┃ ┣ 📜FitizenApplication.java
 ┃ ┃ ┃ ┗ 📜Test.java
```
# front end
```java
📦templates
 ┗ 📂th
 ┃ ┣ 📂board
 ┃ ┃ ┣ 📜edit.html
 ┃ ┃ ┣ 📜list.html
 ┃ ┃ ┣ 📜view.html
 ┃ ┃ ┗ 📜write.html
 ┃ ┣ 📂boardcomments
 ┃ ┃ ┗ 📜boardcomments.html
 ┃ ┣ 📂chall
 ┃ ┃ ┣ 📜.DS_Store
 ┃ ┃ ┣ 📜addProofShotForm.html
 ┃ ┃ ┣ 📜categoryByChallList.html
 ┃ ┃ ┣ 📜challCarousel.html
 ┃ ┃ ┣ 📜challengeAddForm.html
 ┃ ┃ ┣ 📜challengeDetail.html
 ┃ ┃ ┣ 📜challengePage.html
 ┃ ┃ ┣ 📜chat.html
 ┃ ┃ ┣ 📜myChallengePage.html
 ┃ ┃ ┣ 📜proofShotMain.html
 ┃ ┃ ┗ 📜trainerChat.html
 ┃ ┣ 📂placereview
 ┃ ┃ ┣ 📜editReview.html
 ┃ ┃ ┗ 📜reviewDetail.html
 ┃ ┣ 📂qna
 ┃ ┃ ┣ 📜qnaAdd.html
 ┃ ┃ ┣ 📜qnaDetail.html
 ┃ ┃ ┗ 📜qnalist.html
 ┃ ┣ 📂trainer
 ┃ ┃ ┣ 📜myConsultation.html
 ┃ ┃ ┣ 📜trainerDetail.html
 ┃ ┃ ┗ 📜trainerList.html
 ┃ ┣ 📂user
 ┃ ┃ ┣ 📜myPage.html
 ┃ ┃ ┣ 📜myPayments.html
 ┃ ┃ ┗ 📜pay.html
 ┃ ┣ 📜footer.html
 ┃ ┗ 📜header.html
```
```java
📦views
 ┣ 📂placereview
 ┃ ┗ 📜map.jsp
 ┣ 📜carousel.jsp
 ┣ 📜deleteUser.jsp
 ┣ 📜exerciseDetail.jsp
 ┣ 📜findId.jsp
 ┣ 📜findMyExercise.jsp
 ┣ 📜findPwd.jsp
 ┣ 📜findResult.jsp
 ┣ 📜footer.jsp
 ┣ 📜header.jsp
 ┣ 📜index.jsp
 ┣ 📜loginForm.jsp
 ┣ 📜registerForm.jsp
 ┗ 📜updateUser.jsp
```