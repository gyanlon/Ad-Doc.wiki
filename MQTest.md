Welcome to the Ad-Doc wiki!
import java.io.IOException;
import java.util.Hashtable;

import com.ibm.mq.MQC;
import com.ibm.mq.MQEnvironment;
import com.ibm.mq.MQException;
import com.ibm.mq.MQGetMessageOptions;
import com.ibm.mq.MQMessage;
import com.ibm.mq.MQPutMessageOptions;
import com.ibm.mq.MQQueue;
import com.ibm.mq.MQQueueManager;

@SuppressWarnings("deprecation")
public class MQDemo {
	public static int port = 1414;
	public static String hostname = "192.168.175.12";
	public static String channel = "SVRCONN_GW";
	public static String qManager = "A001_OUT";
	public static String inputQName = "SERVICE.REQUEST.OUT";
	public static String outputQName = "SERVICE.REQUEST.OUT";

	public static void main(String[] args) {

		MQQueueManager qMgr;

		MQEnvironment.hostname = hostname;
		MQEnvironment.channel = channel;
		MQEnvironment.port = port;
		MQEnvironment.CCSID = 1208;

		Hashtable<String, Object> props = new Hashtable<String, Object>();
		props.put(MQC.HOST_NAME_PROPERTY, hostname);
		props.put(MQC.PORT_PROPERTY, port);
		props.put(MQC.CHANNEL_PROPERTY, channel);
		props.put(MQC.CCSID_PROPERTY, 1208);
		props.put(MQC.USER_ID_PROPERTY, "demo");
		props.put(MQC.PASSWORD_PROPERTY, "demo");

		try {
			qMgr = new MQQueueManager(qManager, props);

			int openOptions = MQC.MQOO_INPUT_AS_Q_DEF | MQC.MQOO_INQUIRE | MQC.MQOO_OUTPUT;

			MQQueue queue = qMgr.accessQueue(inputQName, openOptions);

			System.out.println("****Current Depth is " + queue.getCurrentDepth());

			putTestMessage(queue);

			MQMessage msg = new MQMessage();
			MQGetMessageOptions gmo = new MQGetMessageOptions();
			gmo.options = MQC.MQGMO_WAIT;
			gmo.waitInterval = 5 * 1000;
			queue.get(msg);// , gmo);

			try {
				byte[] msgContent = new byte[msg.getMessageLength()];
				msg.readFully(msgContent);
				System.out.println(String.format("Read the message : %s from %s ", new String(msgContent), queue));
			} catch (Exception e) {
				e.printStackTrace();
			}

			queue.close();
			qMgr.disconnect();
		} catch (MQException ex) {
			System.out.println("An MQSeries error occurred : Completion code " + ex.completionCode + " Reason code "
					+ ex.reasonCode);

			ex.printStackTrace();
		} catch (Exception ex) {
			System.out.println("An error occurred whilst writing to the  message buffer: " + ex);
		}

	}

	private static void putTestMessage(MQQueue queue) throws IOException, MQException {
		MQMessage testMsg = new MQMessage();
		String strMsg = "Hello World!";
		testMsg.writeUTF(strMsg);
		MQPutMessageOptions pmo = new MQPutMessageOptions();
		System.out.println(String.format("Put the message : %s to %s ", strMsg, queue));
		queue.put(testMsg, pmo);
	}
}