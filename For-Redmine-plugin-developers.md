#### How to use async notifications?

If you want to integrate Faye async notifications in your plugin you need to register your own channels and events in your ```init.rb``` file : each channel can have many events. It may also have an optional ```target``` parameter which can be a string or a Proc.

    ## it must be OUTSIDE of the Redmine::Plugin.register block

    AsyncNotifications.register_channel :channel_test do
      target Proc.new { User.current.login }
      event  :event1
      event  :event2
      event  :event3
    end

    AsyncNotifications.register_channel :broadcast do
      target 'broadcast'
      event  :event1
      event  :event2
      event  :event3
    end

The rest is handled by the plugin ;)

To check that it's working go in Redmine and load any page. Then edit with Firebug. At the bottom you should have something like that :

    <div data-url="/my/notifications" id="notifications" style="display: none;">
      <script type="text/javascript">
        if (typeof Danthes != 'undefined') { Danthes.sign({"server":"http://redmine.example.net/faye","timestamp":1427061870776,"channel":"/channel_test/admin","signature":"8416c90289dbdbd35130da4018d376b5469c1793"}) }
      </script>
    </div>
    <script>
      $(document).ready(function() { setAsyncNotifications(); });
    </script>

You should also see connections to Faye and errors if any.

Note that if your browser or your connection don't support WebSockets it will fallback to long-polling mode automatically.