# ToDo
## A. Crashes / runtime traps

# UInt16(port) traps on an out-of-range port → app crash. 

PuTTY/Backends/TCPBackend.swift:26-39. start() guards only port > 0, then NWEndpoint.Port(rawValue: UInt16(port))!. UInt16.init(_ source: Int) traps ("Not enough bits to represent the passed value") when port > 65535, and the ! is unnecessary. Port entry isn't range-checked: ConfigWindowController.portCommitted (ConfigWindowController.swift:569) and commitText (:552-560) accept any Int, and K.port can come from a saved plist. Fix: validate 1...65535, use UInt16(exactly: port), drop the !, and guard.

# UInt8(...) traps in telnet NAWS / rlogin window-size. 

TelnetBackend.swift:45-53 (UInt8(cols >> 8), UInt8(rows >> 8) …) and RloginBackend.swift:52-57. UInt8(Int) traps if the value isn't 0...255. Realistically safe for sane window sizes, but unlike UInt16(port) it's not the headline bug; use UInt8(truncatingIfNeeded:) and clamp to 0xFFFF. (The actual NAWS bug is #3.)

## B. Protocol / logic defects (verified in code)

# Telnet NAWS isn't IAC-escaped — escapeIAC is a no-op stub. 

TelnetBackend.swift:63: private func escapeIAC(_ bytes:[UInt8], skipFraming:Bool) -> [UInt8] { bytes }. It's called from setSize (:52) whose comment says "Escape any 255 in the size bytes", but nothing escapes. IAC is 0xFF. If a size byte equals 0xFF (e.g. width/height byte 0xFF, cols=255, rows=255, 511, 65535, …), the 0xFF inside IAC SB NAWS … IAC SE is read as IAC, corrupting the subnegotiation. Fix: inside the 4 data bytes, double 0xFF → 0xFF 0xFF, leaving the IAC SB / IAC SE framing intact. (Related: the same outgoing doubling already done for user data in transformOutgoing.)

# Telnet subnegotiation parsing is incorrect. 

TelnetBackend.swift:78-89. .sbiac/.sbEnd: any byte after IAC triggers handleSubnegotiation() and resets to .data; rstate = (b == SE) ? .data : .data. It does not handle IAC IAC (escaped 0xFF) inside SB…SE (append 0xFF, stay in subnegotiation) and ends subnegotiation on any IAC x, not just IAC SE. It happens to work for the one incoming case handled (IAC SB TTYPE 1 IAC SE, handleSubnegotiation :123-131) but isn't protocol-correct. Fix: proper .sbiac → (IAC+IAC → append 0xFF, stay; IAC+SE → end; other IAC+cmd → …).

# Rlogin first byte isn't swallowed. 

RloginBackend.swift:33-46. The comment says "The first byte from the server is a 0 handshake-ack; after that it's a plain stream," but transformIncoming forwards it. BSD rlogin servers send an initial \0; it ends up in the terminal. Fix: track a firstByte flag and drop a leading 0x00. (Secondary: if b == 0x80 triggers sendWindowSize() for any 0x80 byte, not just a server request.)

# IP-version selection is broken. 

TCPBackend.swift:34-37. case .ipv4: params.requiredInterfaceType = .other; …. requiredInterfaceType filters interface type (Wi-Fi/wired/other), not IP address family; .other will typically prevent connecting. .ipv6 (AddressFamily.ipv6) is never handled. K.addressFamily is offered in the UI. Fix: if let ip = params.defaultProtocolStack.internetProtocol as? NWProtocolIP.Options { ip.version = .v4 / .v6 }. And BackendFactory.swift:46 doesn't pass K.addressFamily for RawBackend, so Raw ignores IPv4/IPv6. K.addressFamily is passed for Telnet/Rlogin (:47-48) and SSH maps -4/-6 (SSHBackend.swift:38-42).

# K.tcpNoDelay is ignored for Raw/Telnet/Rlogin. 

TCPBackend.swift:31-33 unconditionally tcp.noDelay = true. The UI ("Disable Nagle's algorithm") has no effect. K.tcpKeepalives (SO_KEEPALIVE) is never applied either. K.pingInterval is only mapped for SSH (ServerAliveInterval, SSHBackend.swift:49-50).

# SSH tcpNoDelay is mapped to the wrong ssh option. 

SSHBackend.swift:51: if conf.getBool(K.tcpNoDelay) == false { args += ["-o", "IPQoS=throughput"] }. IPQoS sets IP TOS; it does not disable Nagle. Fix: args += ["-o", "TCPNoDelay=no"]. K.tcpKeepalives should map to -o TCPKeepAlive=…, and when tcpNoDelay is true, TCPNoDelay=yes.

# SSH "1 (INSECURE)" picks ssh -1, which modern OpenSSH doesn't support. 

SSHBackend.swift:37, reachable via K.sshprot=0 (ConfigModel.swift:381). /usr/bin/ssh on current macOS has removed SSH-1; ssh -1 errors. -2 is fine. Recommend dropping the SSH-1 option or not offering it.

# SSH K.termtype is not propagated. 

SSHBackend drives /usr/bin/ssh under pty_spawn → execv (PTYSpawn.c:23-26), which doesn't set TERM, and K.termtype (default "xterm") is never passed. Remote TERM depends on whatever TERM is in the app's environment (often unset for a GUI app). K.termtype is used by Telnet (TTYPE) and Rlogin. Fix: set TERM in the child environment (e.g. setenv in pty_spawn or execve).

# SSH K.sshNoShell does nothing. 

SSHBackend.swift. The UI "Don't start a shell or command at all" is shown (ConfigModel.swift:376) but no -N is appended.

# SSH waitpid(WNOHANG) + status == 0 misreports clean. 

SSHBackend.swift:109-114. var status=0; if childPID>0 { waitpid(childPID,&status,WNOHANG) }; let clean = (status == 0). If waitpid returns 0 (child not yet reaped — and the pty often signals EOF before the child exits), status stays 0, so clean == true. A failed ssh (e.g. exit 255 / killed) can be reported clean: true, and backendDidClose then closes the window under CloseOnExit=cleanOnly. Also it doesn't check waitpid's return, WIFEXITED, or WEXITSTATUS, and doesn't check WIFSIGNALED. Fix: blocking waitpid(pid, &status, 0); clean = WIFEXITED(status) && WEXITSTATUS(status) == 0.

# close() doesn't reap the child. 

SSHBackend.swift:134-138 / SerialBackend. kill(childPID, SIGHUP) but no waitpid; source?.cancel() (cancel handler close(fd)) but no waitpid. Killed ssh children become zombies. SerialBackend.close() cancels source + fd=-1; relies on cancel handler close(fd). Fix: waitpid after kill.

# A self-cancel triggers backendDidClose(clean: true). 

TCPBackend.swift:60-61. close() → conn?.cancel() → .cancelled → backendDidClose(clean: true, message: nil). TerminalWindowController.backendDidClose (:103-115) then applies CloseOnExit. Consequences:
restartSession() (TerminalWindowController.swift:151-159) calls backend.close(), then builds a new backend; the old backend's async .cancelled still calls backendDidClose, which can window?.close() (:111) under always/cleanOnly. The old backend isn't checked for identity.
windowWillClose (:192-195) and shutDown (:201) call backend.close(), again re-entering backendDidClose. backendDidClose isn't idempotent and doesn't ignore cancellations initiated by the app. Fix: have close() suppress the callback, ignore .cancelled, and verify the sender is the current backend.

# Ldisc.setServerEcho is never called.

 Ldisc.swift:38-45, and TelnetBackend on server WILL ECHO only sends IAC DO ECHO + a report (TelnetBackend.swift:106-112). Local echo/editing (K.localecho/K.localedit auto) is not adjusted when the server says it will echo (or stops). backendDidConnect → ldisc.recompute() only uses ldiscWantsEcho. Fix: relay server echo changes to ldisc.setServerEcho.
Clear Scrollback doesn't clear scrollback. TerminalWindowController.swift:175 clearScrollback() { emulator.reset(hard: false); … }. TerminalEmulator.reset only does scrollback.removeAll() if hard (TerminalEmulator.swift:126-131). With hard: false, scrollback is untouched (and reset also resets cursor/modes, which a "clear scrollback" shouldn't). Same gap for ESC[3J: eraseDisplay case 2, 3 (:441-443) doesn't clear scrollback. K.noRemoteClearScroll is not consulted. Fix: clear scrollback for the 

# clear-scrollback action and for ESC[3J, honoring K.noRemoteClearScroll; don't reset everything.

# K.lineCodepage is a String key but driven by an Int droplist. 

Conf.swift:149 set(K.lineCodepage, "UTF-8"); K.lineCodepage = "LineCodePage". ConfigModel.swift:279-283 .droplist("Remote character set:", K.lineCodepage, [("UTF-8",0),("ISO-8859-1",1),("ISO-8859-15",2)]). ConfigWindowController.droplist does pop.selectItem(withTag: conf.getInt(key)) (getInt returns 0 for a .string) and dropChanged does conf.set(k, sender.selectedTag()) (:549-551), storing .int. Then conf.getStr(K.lineCodepage) returns "" (Conf.getStr only returns .string), so TerminalWindowController emulator.utf8 = …getStr(K.lineCodepage).uppercased().contains("UTF-8") (:27) becomes false, even choosing "UTF-8". The saved plist then stores an Int and SettingsStore.load (case .string) drops it. K.lineCodepage also doesn't actually select a charset anyway (K.noRemoteCharset, K.vtmode, K.utf8linedraw unused; only UTF-8 vs. a Latin-1 UnicodeScalar(b) toggle). Fix: store strings for K.lineCodepage (add a string droplist or map tag→name); don't reuse the Int droplist.

# Paste mishandles CRLF and ignores bracketed paste. 

TerminalWindowController.swift:125-129. text.replacingOccurrences(of:"\n", with:"\r"). "\r\n" → "\r\r". And it doesn't wrap in ESC[200~ … ESC[201~ when emulator.bracketedPaste, doesn't honor K.noBracketedPaste, K.pasteControls, and (for non-SSH) Ldisc still processes pasted control bytes/line editing. Also replacingOccurrences + Ldisc both can turn \n/\r into commits. Fix: normalize \r\n/\n→\r first; add bracketed-paste framing; filter controls per K.pasteControls.

# Ldisc.interactive is unused. 

Ldisc.swift:47. func send(_ bytes:[UInt8], interactive:Bool); terminalViewSend passes interactive: true, terminalViewPaste false, but the body ignores it.

# K.telnetNewline / K.telnetKeyboard not implemented. 

K.telnetNewline ("Return key sends Telnet New Line instead of ^M", Conf default true) isn't read; Ldisc.flushLine sends bare 0x0d (and CRLF only for .raw, Ldisc.swift:82-90), and TelnetBackend.transformOutgoing only doubles IAC. K.telnetKeyboard isn't read; K.passiveTelnet, K.rfcEnviron aren't read. CR/LF handling also doesn't honor K.crhaslf/K.lfhascr.

# answerback is set but ^E isn't answered. 

emulator.answerback is assigned (TerminalWindowController.swift:26, K.answerback, default "PuTTY"), but TerminalEmulator.control (:240-256) has no 0x05 (ENQ) case. answerback is never used. Fix: case 0x05: send(answerback).

# K.lfhascr / K.crhaslf not applied. 

Conf + UI (ConfigModel.swift:152-153) but TerminalEmulator.control case 0x0a,0x0b,0x0c: lineFeed(); if autoNewline cx=0 (:247-250) and case 0x0d: cx=0. No implicit-CR-in-LF / implicit-LF-in-CR. K.lfhascr/K.crhaslf unused.

# K.decOriginMode not applied. Conf + UI; emulator.originMode is only set via ESC[?6h/l (setMode case 6), never initialized from K.decOriginMode in TerminalWindowController. 

K.appCursor/K.appKeypad likewise not applied (emulator.appCursorKeys/appKeypad hard-coded false, TerminalEmulator.swift:67-68). And K.noApplicC is honored in Keyboard but K.noApplicK is not (Keyboard.swift:91,:514), and K.noApplicK's appKeypad half isn't implemented; K.nethackKeypad unused; numeric-keypad keys aren't translated at all (only arrows/F-keys/editing cluster in Keyboard.swift).

# 0x7F (DEL) is printed, not handled. 

TerminalEmulator.ground :202-233. if b < 0x20 { control(b); return }; 0x7F falls through to putByteChar(0x7F). K.noDbackspace ("Disable destructive backspace on server sending ^?", default false) isn't consulted. Fix: if b == 0x7f { if !noDbackspace { if cx>0 cx-=1 }; return }. (Related: control only handles 0x08, not 0x7F.)

# A control byte inside a UTF-8 multi-byte sequence doesn't reset utf8Rem. 

TerminalEmulator.ground :202-232. if b < 0x20 { control(b); return } runs before the UTF-8 branch, so a stray CR/LF/etc. between a lead byte and its continuation leaves utf8Rem set; a following byte can then be mis-consumed as a continuation (e.g. \xC3 \x0A \xA9 → é). Malformed-input only, but incorrect. Fix: reset utf8Rem on any non-continuation byte.

# K.noDbackspace... plus K.noRemoteClearScroll, K.noRemoteResize, K.noAltScreen, K.noMouseRep, K.noBracketedPaste not consulted. 

See #24/#16. setMode (TerminalEmulator.swift:524-552) always enables 1000/1002/1003, 1006, 1049/47/1047, 2004, and case 3 clears/resizes; setAltScreen always switches; K.noRemoteWintitle is checked. Also, TerminalView never sends mouse reports to the backend even when mouseReporting != 0; K.mouseOverride/K.rectSelect unused. And K.noRemoteResize doesn't gate windowDidResize.

# Cursor blink is wired to trigger redraws but the cursor is always drawn. 

TerminalView.startBlink (:317-325) checks K.blinkCur, drawCursor (:137-157) ignores blinkOn. K.blinkCur ("Cursor blinks", default false) has no effect. K.blinkText does work.

# Bell overload is not implemented. 

TerminalWindowController.terminalBell (:74-80) always NSSound.beep()/flash. K.bellovl, K.bellovlN, K.bellovlT, K.bellovlS are exposed (ConfigModel.swift:204-207) but unused.

# reset(hard:) is incomplete. 

TerminalEmulator.reset :118-134. On hard reset (RIS, ESC c, resetTerminal) it clears grid/scrollback but not wrapMode, mouseReporting, mouseSGR, bracketedPaste, savedPrimary, scrollback (only if hard, but reset(hard:false) from clearScrollback … see #16), altScreen. And clearScrollback uses hard:false.

# SerialBackend. (a) SerFlow.dsrdtr is offered in the UI (ConfigModel.swift:447-450) but configure() only implements xonxoff/rtscts, default: break. 

(b) mark/space parity are "best effort" and actually produce even parity (PARENB without PARODD); macOS termios has no mark/space. (c) send(_:) does a single write, no loop, ignoring short writes/EINTR. (d) startReading handles n>0/n==0 but not n<0; a serial error can spin the dispatch source. (e) close() cancels source + fd=-1, relying on cancel handler close(fd). K.serstopbits, K.serdatabits, K.serspeed, K.serparity, K.serline are passed through; K.serstopbits=3 (1.5) collapses to 1 stop bit.

# .supdup silently falls back to raw TCP. 

BackendFactory.swift:51, PuttyProtocol.supdup. No SUPDUP backend; it connects raw on port 95. PuttyProtocol.displayName/storageName/defaultPort are correct. (Minor, but it's a "protocol" radio that doesn't do its named protocol.)

# TCPBackend .failed + receiveLoop can double-report close.

failed→backendDidClose(clean:false); conn isn't cancelled; receiveLoop on error→backendDidClose(clean:false); isComplete→clean:true. Not idempotent (see #14).


## C. Config keys exposed in UI that are read by nothing

(These don't crash, but the option has no effect; many are noted above.) K.lfhascr, K.crhaslf, K.decOriginMode, K.answerback (set but unused, #21), K.appCursor, K.appKeypad, K.noApplicK, K.nethackKeypad, K.noDbackspace, K.noRemoteClearScroll, K.noRemoteResize, K.noAltScreen, K.noMouseRep, K.noBracketedPaste, K.noRemoteCharset, K.utf8linedraw, K.vtmode, K.rawcnp, K.cjkAmbigWide, K.noArabicShaping, K.noBidi, K.ansiColour, K.xterm256Colour, K.trueColour, K.eraseToScrollback, K.scrollbar (scrollView is created but never added; no scrollbar), K.hideMouseptr, K.winNameAlways, K.remoteQTitleAction, K.blinkCur, K.bellovl*, K.pasteControls, K.mouseOverride, K.rectSelect, K.tcpNoDelay (TCP side, #7), K.tcpKeepalives, K.usernameFromEnv, K.telnetKeyboard, K.telnetNewline, K.rfcEnviron, K.passiveTelnet, K.termtype (SSH, #10), K.sshNoShell, K.ssh2desCBC, K.sshNoUserauth, K.sshShowBanner, K.tryKiAuth, K.tryagent, K.preferKnownHostKeys, K.rekeyTime, K.rekeyData, K.x11Display, K.loghost, K.sshNoShell, session logging entirely (K.logtype, K.logfilename, K.logxfovr, K.logflush, K.logheader, K.logomitpass, K.logomitdata, LogType, LogClash — a full "Session logging" panel in ConfigModel.loggingControls, no logging code anywhere), K.pingInterval (only SSH), K.addressFamily (raw #6; .ipv4 broken #5; .ipv6 unhandled), K.localecho/K.localedit for SSH (SSH bypasses Ldisc; terminalViewSend if ssh backend.send, terminalViewPaste same; K.localecho/K.localedit only affect non-SSH). K.noRemoteWintitle, K.warnOnClose, K.closeOnExit, K.wrapMode, K.bce, K.blinkText, K.mouseautocopy, K.scrollOnKey, K.scrollOnDisp, K.bkspIsDelete, K.rxvtHomeEnd, K.funkyType, K.sharrowType, K.noApplicC, K.cursorType, K.font, K.windowBorder, K.wintitle, K.lineCodepage, K.termtype, K.termspeed, K.protocol, K.host, K.port, K.keyfile, K.remoteCmd, K.nopty, K.agentfwd, K.x11Forward, K.compression, K.sshprot, K.serline, K.serspeed, K.serdatabits, K.serstopbits, K.serparity, K.serflow, K.localusername, K.username, K.loghost… are read. (Listed for completeness; only the unused ones are bugs.)

## D. Minor / robustness / threading / hygiene

# SettingsStore.save swallows all errors 

(try? on PropertyListSerialization.data and .write). Silent data loss.

# SettingsStore.sessionList says "Default Settings first" but only returns saved files; 

ConfigWindowController adds it. load("Default Settings") handles it. encodeName allows ./-, escapes %, /, etc.; decodeName. save(as:"")... saveSession maps empty→"Default Settings". Fine. url(for:) not defending .. (but appendingPathComponent("..").appendingPathExtension("plist") → ...plist, not a real ..).

# Conf.getInt/getBool silently coerce across types (.string→0/false; .bool↔.int). 

This is what makes #17 dangerous; persisted type mismatches aren't surfaced. Conf has no schema validation. SettingsStore.load tries to coerce but can't recover (#17).

# K.serstopbits etc not range-checked; 

K.width/K.height not (TerminalEmulator clamps to ≥1, windowDidResize max(1,…), but K.savelines, K.windowBorder, K.serdatabits, K.serspeed, K.bellovlN, K.pingInterval aren't). K.serspeed map[baud] ?? B9600. K.serdatabits default CS8. Negative K.windowBorder. K.savelines max(0,…). K.port #1.

# emulator applySGR doesn't clamp 0–255 for .indexed/.rgb. 

TermColor.indexed(999), .rgb(-1,…,999). TerminalView clamps .indexed for palette lookup (nsColor guards; i<16 + idx&7; i<256 else 22) but .rgb passes CGFloat(r)/255 to NSColor(srgbRed:…). A server can emit ESC[38;5;999m / ESC[38;2;999;999;999m. Not a crash, but unvalidated. TermColor.indexed(-1). Int(paramStr) ?? 0.

# CSI Int(paramStr) ?? 0 can produce huge/negative params. 

param/paramRaw then clamp per-op, but Int("99999999999999999999")→nil→0, and Int("-5")→-5. setScrollRegion, moveCursor, applySGR, erase*, insert*, delete*, scrollUp/Down mostly clamp, but applySGR .indexed(p-30), .rgb, case 90-97 etc. don't clamp (-30, 999, -1). params[i]==0→def. scrollRegion top<bot. Robustness.

# CSI doesn't handle : 

subparameters (38:5:n, 38:2::r:g:b, 4:1). csiByte 0x3a → dispatchCSI(0x3a). 4;…, 38;5;…, 38;2;… work. ; empty params Int("")→nil→0.

# ESC[… intermediate bytes 0x20...0x2f ignored, 

csiPrivate only 0x3f, no </=/>. PState.ignore, .charset, .hash, .oscEsc. OSC oscString accumulates raw bytes (no UTF-8 decode); oscByte UnicodeScalar(b). finishOSC oscString not cleared if no ;. oscEscByte. K.noRemoteWintitle checked. OSC 0/2. Only osc==0||2. K.remoteQTitleAction.

# TerminalEmulator.wrapNext/wrapMode. 

if cx>=cols cx=cols-1. wrapNext. tab. eraseLine. Seems OK. wrapMode not reset on reset. K.noRemoteResize.

# wideTrailer is always false; 

no wide-character handling. TermCell.wideTrailer, TerminalView.drawLine if cell.wideTrailer. No East-Asian width; K.cjkAmbigWide. K.noArabicShaping/K.noBidi.

# TerminalEmulator.reset(hard:false) 

resets cursor + modes (used by clearScrollback, #16).

# TerminalWindowController.restartSession doesn't reset connected/closedCleanly, 

rebuilds backend, old .cancelled (#14). restartSession backend.close(). backend.delegate=self. ldisc.