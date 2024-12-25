# Backend 
```java
📦fitizen
 ┣ 📂Dto
 ┃ ┣ 📜ConsultLastMessageDTO.java
 ┃ ┣ 📜MychatListDTO.java
 ┃ ┣ 📜SchedulerDTO.java
 ┃ ┗ 📜orderProductDTO.java
 ┣ 📂config
 ┃ ┣ 📜DataSourceConfig.java
 ┃ ┣ 📜SecurityConfig.java
 ┃ ┣ 📜WebMvcConfig.java
 ┃ ┗ 📜WebSocketConfiguration.java
 ┣ 📂controller
 ┃ ┣ 📂Trainer
 ┃ ┃ ┣ 📜ConsultationController.java
 ┃ ┃ ┗ 📜TrainerController.java
 ┃ ┣ 📂board
 ┃ ┃ ┣ 📜BoardCommentController.java
 ┃ ┃ ┗ 📜BoardController.java
 ┃ ┣ 📂challenge
 ┃ ┃ ┣ 📜ChallCommentController.java
 ┃ ┃ ┣ 📜ChallengController.java
 ┃ ┃ ┣ 📜ChallengeScheduler.java
 ┃ ┃ ┣ 📜ProofCommentController.java
 ┃ ┃ ┗ 📜ProofShotBoardController.java
 ┃ ┣ 📂placereview
 ┃ ┃ ┗ 📜ReviewController.java
 ┃ ┣ 📂store
 ┃ ┃ ┣ 📜CartController.java
 ┃ ┃ ┗ 📜ShopController.java
 ┃ ┣ 📜AdminController.java
 ┃ ┣ 📜ChatController.java
 ┃ ┣ 📜EmailController.java
 ┃ ┣ 📜IndexController.java
 ┃ ┣ 📜LoginController.java
 ┃ ┣ 📜PaymentController.java
 ┃ ┣ 📜QnaController.java
 ┃ ┣ 📜RegisterController.java
 ┃ ┗ 📜UserController.java
 ┣ 📂dao
 ┃ ┣ 📜UserDao.java
 ┃ ┗ 📜UserDaoImpl.java
 ┣ 📂domain
 ┃ ┣ 📂Trainer
 ┃ ┃ ┣ 📜ConsultMessage.java
 ┃ ┃ ┣ 📜Consultation.java
 ┃ ┃ ┗ 📜Trainer.java
 ┃ ┣ 📂board
 ┃ ┃ ┣ 📜Board.java
 ┃ ┃ ┣ 📜BoardComment.java
 ┃ ┃ ┣ 📜BoardFilesVO.java
 ┃ ┃ ┗ 📜BoardLike.java
 ┃ ┣ 📂challenge
 ┃ ┃ ┣ 📜ChallAlim.java
 ┃ ┃ ┣ 📜ChallCategory.java
 ┃ ┃ ┣ 📜ChallComment.java
 ┃ ┃ ┣ 📜Challenge.java
 ┃ ┃ ┣ 📜ConsultAlim.java
 ┃ ┃ ┣ 📜Message.java
 ┃ ┃ ┣ 📜Participation.java
 ┃ ┃ ┣ 📜PhotoVerification.java
 ┃ ┃ ┣ 📜ProofComment.java
 ┃ ┃ ┣ 📜ProofShotBoard.java
 ┃ ┃ ┗ 📜Rewards.java
 ┃ ┣ 📂pay
 ┃ ┃ ┣ 📜Payment.java
 ┃ ┃ ┗ 📜SpendingPoint.java
 ┃ ┣ 📂placereview
 ┃ ┃ ┣ 📜Place.java
 ┃ ┃ ┗ 📜Review.java
 ┃ ┣ 📂store
 ┃ ┃ ┣ 📜CartItem.java
 ┃ ┃ ┣ 📜Order.java
 ┃ ┃ ┣ 📜OrderProduct.java
 ┃ ┃ ┗ 📜Product.java
 ┃ ┣ 📜QNA.java
 ┃ ┣ 📜User.java
 ┃ ┣ 📜UserValidator.java
 ┃ ┗ 📜VideoAnalysis.java
 ┣ 📂fastApi
 ┃ ┗ 📜AiServer.java
 ┣ 📂handler
 ┃ ┣ 📜AlarmWebSocketHandler.java
 ┃ ┣ 📜Base64Image.java
 ┃ ┣ 📜CustomAuthenticationSuccessHandler.java
 ┃ ┗ 📜WebSocketHandler.java
 ┣ 📂interceptor
 ┃ ┗ 📜HttpHandshakeInterceptor.java
 ┣ 📂mapper
 ┃ ┣ 📂Trainer
 ┃ ┃ ┣ 📜ConsultationMapper.java
 ┃ ┃ ┗ 📜TrainerMapper.java
 ┃ ┣ 📂board
 ┃ ┃ ┣ 📜BoardCommentMapper.java
 ┃ ┃ ┣ 📜BoardLikeMapper.java
 ┃ ┃ ┣ 📜BoardMapper.java
 ┃ ┃ ┗ 📜FileMapper.java
 ┃ ┣ 📂challenge
 ┃ ┃ ┣ 📜ChallCommentMapper.java
 ┃ ┃ ┣ 📜ChallengeMapper.java
 ┃ ┃ ┣ 📜ParticipationMapper.java
 ┃ ┃ ┣ 📜ProofCommentMapper.java
 ┃ ┃ ┗ 📜ProofShotBoardMapper.java
 ┃ ┣ 📂placereview
 ┃ ┃ ┣ 📜PlaceMapper.java
 ┃ ┃ ┗ 📜ReviewMapper.java
 ┃ ┣ 📂store
 ┃ ┃ ┣ 📜CartMapper.java
 ┃ ┃ ┗ 📜ShopMapper.java
 ┃ ┣ 📜ChatMapper.java
 ┃ ┣ 📜PaymentMapper.java
 ┃ ┣ 📜QnaMapper.java
 ┃ ┣ 📜UserMapper.java
 ┃ ┗ 📜VideoAnalysisMapper.java
 ┣ 📂service
 ┃ ┣ 📂Trainer
 ┃ ┃ ┣ 📜ConsultationService.java
 ┃ ┃ ┗ 📜TrainerService.java
 ┃ ┣ 📂board
 ┃ ┃ ┣ 📜BoardCommentService.java
 ┃ ┃ ┣ 📜BoardService.java
 ┃ ┃ ┣ 📜FileService.java
 ┃ ┃ ┗ 📜PageService.java
 ┃ ┣ 📂challenge
 ┃ ┃ ┣ 📜ChallCommentService.java
 ┃ ┃ ┣ 📜ChallengeService.java
 ┃ ┃ ┣ 📜ParticipationService.java
 ┃ ┃ ┣ 📜ProofCommentService.java
 ┃ ┃ ┗ 📜ProofShotBoardService.java
 ┃ ┣ 📂placereview
 ┃ ┃ ┣ 📜PlaceService.java
 ┃ ┃ ┣ 📜PlaceServiceImpl.java
 ┃ ┃ ┗ 📜ReviewService.java
 ┃ ┣ 📂store
 ┃ ┃ ┣ 📜CartService.java
 ┃ ┃ ┗ 📜ShopService.java
 ┃ ┣ 📜ChatService.java
 ┃ ┣ 📜EmailService.java
 ┃ ┣ 📜PaymentService.java
 ┃ ┣ 📜QnaService.java
 ┃ ┣ 📜UserService.java
 ┃ ┗ 📜VideoAnalysisService.java
 ┣ 📜FitizenApplication.java
 ┗ 📜Test.java
```
# Frontend
```java
📦templates
 ┗ 📂th
 ┃ ┣ 📂admin
 ┃ ┃ ┣ 📜trainers.html
 ┃ ┃ ┗ 📜users.html
 ┃ ┣ 📂board
 ┃ ┃ ┣ 📜edit.html
 ┃ ┃ ┣ 📜list.html
 ┃ ┃ ┣ 📜view.html
 ┃ ┃ ┗ 📜write.html
 ┃ ┣ 📂chall
 ┃ ┃ ┣ 📜.DS_Store
 ┃ ┃ ┣ 📜addProofShotForm.html
 ┃ ┃ ┣ 📜categoryByChallList.html
 ┃ ┃ ┣ 📜challCarousel.html
 ┃ ┃ ┣ 📜challengeAddForm.html
 ┃ ┃ ┣ 📜challengeDetail.html
 ┃ ┃ ┣ 📜challengeEdit.html
 ┃ ┃ ┣ 📜challengePage.html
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
 ┃ ┃ ┣ 📜trainerCarousel.html
 ┃ ┃ ┣ 📜trainerDetail.html
 ┃ ┃ ┗ 📜trainerList.html
 ┃ ┣ 📂user
 ┃ ┃ ┣ 📜myChallenges.html
 ┃ ┃ ┣ 📜myConsultation.html
 ┃ ┃ ┣ 📜myInfoPage.html
 ┃ ┃ ┣ 📜myOrder.html
 ┃ ┃ ┣ 📜myPage.html
 ┃ ┃ ┗ 📜myPayments.html
 ┃ ┣ 📜chatBot.html
 ┃ ┣ 📜chatUsers.html
 ┃ ┣ 📜footer.html
 ┃ ┣ 📜header.html
 ┃ ┣ 📜noaccess.html
 ┃ ┣ 📜uploadVideo.html
 ┃ ┣ 📜videoDetail.html
 ┃ ┗ 📜videoList.html
```
```java
📦views
 ┣ 📂placereview
 ┃ ┗ 📜map.jsp
 ┣ 📜addProduct.jsp
 ┣ 📜aiResult.jsp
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
 ┣ 📜shopCart.jsp
 ┣ 📜shopDetail.jsp
 ┣ 📜shopList.jsp
 ┗ 📜updateUser.jsp
```