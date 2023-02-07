## Welcome to the dev2023 wiki!

### Keyboard Hook
```
public void startKeyboardHook(){
    keyboardHook = new GlobalKeyboardHook(true); // Use false here to switch to hook instead of raw input

    for (Entry<Long, String> keyboard : GlobalKeyboardHook.listKeyboards().entrySet()) {
        System.out.format("%d: %s\n", keyboard.getKey(), keyboard.getValue());
    }
    
    keyboardHook.addKeyListener(new GlobalKeyAdapter() {
    
        @Override 
        public void keyPressed(GlobalKeyEvent event) {
            System.out.println(event);
            if (event.getVirtualKeyCode() == GlobalKeyEvent.VK_CONTROL) {
                shlSpeakerApp.getDisplay().asyncExec(new Runnable() {                       
                    @Override
                    public void run() {
                        startAudioCapture(false);
                    }
                });
                
            }
        }
        
        @Override 
        public void keyReleased(GlobalKeyEvent event) {
            shlSpeakerApp.getDisplay().asyncExec(new Runnable() {                       
                @Override
                public void run() {
                    stopAudioCapture(false);
                }
            });
        }
    });
}

public void stopKeyboardHook(){
    keyboardHook.shutdownHook();
}
```