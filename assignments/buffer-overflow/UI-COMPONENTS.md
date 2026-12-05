# Shared Atlas UI component decisions

## Inertia Cube
Status: accepted interaction reference; extraction planned after Assignment 05 review.
Reference: assignments/buffer-overflow/index.html on this branch.
Contract:
- Auto-rotate gently while idle.
- Mouse/touch drag takes direct control of the current orientation.
- Release retains orientation and angular momentum, then gradually returns to idle speed.
- No orientation snap on release; reset is explicit.
- Respect reduced motion and motion settings.
- Future shared component accepts interchangeable face content, dimensions and visual theme.
- Test on desktop, touch and keyboard.

## Liquid Glass Slider
Status: existing canonical component requested; source not yet located.
Reuse the original Cipher Atlas / portfolio slider implementation rather than creating another variant.
Preserve the original glass appearance and velocity-dependent thumb behavior; keep displayed values in sync, bounded and keyboard-accessible. Verify the source before replacing the native control.

## Presentation shell
Network Atlas header is the visual reference. Brand link returns to assignment library; desktop chapter tabs in the top bar, responsive tabs on mobile, borderless navigation, Present fullscreen control.
The globe redesign remains out of scope for Assignment 05.
