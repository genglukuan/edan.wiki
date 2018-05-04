
public class MailUtils
{
  private static Logger logger = Logger.getLogger("mailUtils");
  
  public static String sendMessage(String smtpHost, String fromMail, String fromUserPassword, String toMail, String subject, String messageText, String messageType)
  {
    try
    {
      logger.info("=================================================================================");
      logger.info("为" + smtpHost + "配置mail session对象");
      Properties props = new Properties();
      props.put("mail.smtp.host", smtpHost);
      props.put("mail.smtp.starttls.enable", "true");
      
      props.put("mail.smtp.auth", "true");
      
      Session mailSession = Session.getInstance(props, new MyAuthenticator(fromMail, fromUserPassword));
      
      logger.info("编写消息from——to:" + fromMail + "——" + toMail);
      InternetAddress fromAddress = new InternetAddress(fromMail);
      MimeMessage message = new MimeMessage(mailSession);
      message.setFrom(fromAddress);
      String[] toMails = toMail.split(",");
      if ((toMails != null) && (toMails.length > 1)) {
        for (String mail : toMails) {
          InternetAddress toAddress = new InternetAddress(mail);
          message.addRecipient(Message.RecipientType.TO, toAddress);
        }
      } else {
        InternetAddress toAddress = new InternetAddress(toMail);
        message.addRecipient(Message.RecipientType.TO, toAddress);
      }
      
      message.setSentDate(Calendar.getInstance().getTime());
      message.setSubject(subject);
      message.setContent(messageText, messageType);
      
      Transport transport = mailSession.getTransport("smtp");
      transport.connect(smtpHost, "发送给短信", fromUserPassword);
      Transport.send(message, message.getRecipients(Message.RecipientType.TO));
      logger.info("message yes");
    } catch (Exception ex) {
      ex.printStackTrace();
      logger.info("发送邮件失败", ex);
      return "500";
    }
    return "200";
  }
}
