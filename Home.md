Welcome to the jRxTx wiki!
=======

* Master: [![Master](https://api.travis-ci.org/openmuc/jrxtx.svg?branch=master)](https://github.com/openmuc/jrxtx/tree/master)
* Develop: [![Develop](https://api.travis-ci.org/openmuc/jrxtx.svg?branch=develop)](https://github.com/openmuc/jrxtx/tree/develop)

# JavaDoc

Since jRxTx is an implementation of the original sun's javacomm api a large part of the JavaDoc can be taken from: http://docs.oracle.com/cd/E17802_01/products/products/javacomm/reference/api/index.html

# Behavior of Serial Streams

Behavior of TCP socket streams returned by Socket.getInputStream() and Socket.getOutputStream():

1. Streams are automatically closed if socket is closed and vice versa.
2. InputStream.read() returns -1 if the stream is closed, which is only the case if the remote side closes the connection.
3. If a thread is blocking in InputStream.read() and another thread closes the associated socket then read() throws a java.net.SocketException (a special IOException)
4. It is possible to set a socket timeout. InputStream.read() throws a SocketTimeoutException (a special IOException) if a timeout occurs.

Streams returned by RXTX behave differently:

1. Are streams automatically closed if a serial port are closed?
2. InputStream naturally cannot be closed by the remote side because there is not active connection that can be closed by the remote.
3. A thread blocking in InputStream.read() cannot be interrupted by closing the associated serial port. Trying to close the serial port while another thread is blocking in read() causes the close() function to block as well.
4. A timeout does not throw an exception but instead returns -1. This is a strange behavior because -1 should only be returned if the stream is closed which is not the case.

It is one objective to enhance jRxTx so that it provides streams that can be used just like TCP socket streams.
