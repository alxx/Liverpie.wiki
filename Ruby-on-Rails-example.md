The IVR thread is as follows: first it says welcome, then it asks for an extension number, and it'll ask 3 times if you don't give it within 10 seconds. Then it logs the number and hangs up the line. Simple!

Remember to disable the authentication in `application.rb` or explicitly for this controller, if that's required in your app.

```ruby
class IvrController < ApplicationController
  # We use just a little Ruby magic to generate get_ and set_ methods so we
  # can easier access the session object, where our state machine keeps its
  # state. This is optional, but it'll let you say set_something(7) instead of
  # session['something'] = 7, and get_something instead of
  # session['something'].
  def self.session_variables(*vars)

    vars.each do |var|
      define_method('get_'+var.to_s) { session[var] }
      define_method('set_'+var.to_s) { |value| session[var] = value }
    end

  end

  session_variables :tries, :extno, :next_step

  # The main method of the state machine
  def state_machine

    if get_next_step.nil?
      render :text => ''
    else

      eval(get_next_step.split(' ').first)
    end
  end

  # Reset the state machine to its initial state
  def reset
    set_next_step 'say_welcome'
    render :text => 'state machine reset' # ignored by Liverpie anyway

  end


  private


  #
  # IVR / State Machine steps below
  #


  def say_welcome
    set_tries 1
    set_extno nil

    msg = send_msg 'playback', 'ivr/8000/ivr-welcome_to_freeswitch.wav', true

    fs_render msg, 'event_name', 'CHANNEL_EXECUTE_COMPLETE'

    set_next_step 'askfor_extno'
  end

  def askfor_extno

    if get_tries > 3
      hangup
    else
      msg = send_msg "read", "0 10 ivr/8000/ivr-enter_ext.wav extno 10000 #,*"

      fs_render msg, 'event_name', 'CHANNEL_EXECUTE_COMPLETE'
      set_next_step 'read_extno'
    end
  end

  def read_extno

    session[:tries] += 1
    set_extno params['variable_extno']
    logger.info "EXTENSION NUMBER: #{get_extno}"

    fs_render 'api sleep 1', 'content_type', 'api/response' # sorta noop

    if get_extno.to_s.empty?

      set_next_step 'askfor_extno'
    else
      set_next_step 'hangup'
    end
  end


  def hangup
    uuid = params['unique_id'].to_s
    msg  = "SendMsg #{uuid}\ncall-command: hangup\n"

    msg << "hangup-cause: SERVICE_NOT_IMPLEMENTED"
    fs_render msg, 'event_name', 'CHANNEL_EXECUTE_COMPLETE'
    set_next_step nil
  end




  #
  # Methods specific to FreeSWITCH below
  #

  def send_msg(app, pars, blocking=true)

    uuid = params['unique_id'].to_s
    msg = "SendMsg #{uuid}\ncall-command: execute\nexecute-app-name: #{app}"

    msg << "\nexecute-app-arg: #{pars}"
    msg << "\nevent-lock:true" if blocking    
  end

  def fs_render(msg, expected_key, expected_value)
    hash = { 'msg' => msg.to_s, 
             'expected_key' => expected_key,
             'expected_value' => expected_value }
    render :text => hash.to_yaml

  end

end
```
				
Put this controller into your Rails application. The URIs are the ones I included in the example liverpie.yml. Try it from your browser, then by calling the configured extension in FreeSWITCH. The extension number you key in should appear in the Rails application log. (As you can see in the code, that number can have up to 10 digits, or end by * or #.)