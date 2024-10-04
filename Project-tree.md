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