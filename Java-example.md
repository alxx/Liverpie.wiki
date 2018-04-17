This has been contributed by Adeel Ansari and it worked with Tomcat.

```java
public class IVRServlet extends HttpServlet {

@Override

    protected void doGet(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        response.getWriter().write("reset"); // not needed though

    }

    @Override
    protected void doPost(HttpServletRequest request, HttpServletResponse response) throws ServletException, IOException {
        String uuid = StringUtils.trimToEmpty(request.getParameter("unique_id"));
        String extNo = StringUtils.trimToEmpty(request.getParameter("variable_extno"));
        HttpSession session = request.getSession();

        String responseStr = null;
        if (session.getAttribute("next-step") == null) {
            responseStr = sayWelcome(uuid, session);
        } else if (((String) session.getAttribute("next-step")).equals("askForExt")) {
            responseStr = askForExt(uuid, session);
        } else if (((String) session.getAttribute("next-step")).equals("readExt")) {
            responseStr = readExt(extNo, session);
        } else if (((String) session.getAttribute("next-step")).equals("hangup")) {
            responseStr = hangup(uuid, session);
        }
        System.out.println(responseStr); // to print the yaml to console

        response.getWriter().print(responseStr);
        response.getWriter().flush();

    }


    String sayWelcome(String uuid, HttpSession session) {
        session.setAttribute("tries", 1);
        session.setAttribute("extNo", null);
        session.setAttribute("next-step", "askForExt");

        String msg = createMessage(uuid, "playback", "ivr/8000/ivr-welcome_to_freeswitch.wav");
        return formatMessageToYaml(msg, "event_name", "CHANNEL_EXECUTE_COMPLETE");

    }


    String askForExt(String uuid, HttpSession session) {
        Integer tries = (Integer) session.getAttribute("tries");
        if (tries > 3) {
            return hangup(uuid, session);
        } else {
            session.setAttribute("next-step", "readExt");
            String msg = createMessage(uuid, "read", "0 10 ivr/8000/ivr-enter_ext.wav extno 10000 #,*");
            return formatMessageToYaml(msg, "event_name", "CHANNEL_EXECUTE_COMPLETE");
        }
    }


    String readExt(String extNo, HttpSession session) {
        Integer tries = (Integer) session.getAttribute("tries") + 1;
        session.setAttribute("tries", tries);
        session.setAttribute("extNo", extNo);

        if (StringUtils.isBlank(extNo)) {
            session.setAttribute("next-step", "askForExt");
        } else {
            session.setAttribute("next-step", "hangup");
        }

        return formatMessageToYaml("api sleep 1", "content_type", "api/response");
    }


    String hangup(String uuid, HttpSession session) {
        session.setAttribute("next-step", null);
        String msg = "SendMsg " + uuid + "\n call-command: hangup\n hangup-cause: SERVICE_NOT_IMPLEMENTED";
        return formatMessageToYaml(msg, "event_name", "CHANNEL_EXECUTE_COMPLETE");
    }


    private String createMessage(String uuid, String app, String args) {
        return "SendMsg " + StringUtils.trimToEmpty(uuid) + "\n call-command: execute \n " +

                "execute-app-name: " + app + "\n execute-app-arg: " + args + "\n event-lock: true";
    }


    private String formatMessageToYaml(String msg, String expectKey, String expectValue) {
        return "---\nmsg: |- \n " + msg + "\nexpected_key: " + expectKey + "\nexpected_value: " + expectValue;
    }
}
```