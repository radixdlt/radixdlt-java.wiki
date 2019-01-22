# Chatbot Tutorial
In this tutorial, we will be building a Radix chatbot from the ground up using the Radix Java Library.

You will learn to:
* Bootstrap and connect to the Radix Distributed Ledger
* Create a Radix Identity
* Create a Radix Address from this identity
* Send and receive encrypted messages to other Radix addresses

# Installation
Install `radixdlt-java` via gradle:
```
implementation 'com.radixdlt:radixdlt-java:0.9.3'
```
# Bootstrap and Connect
Start by creating your ChatBot class and initialize your connection to a Radix Universe via `RadixUniverse.initialize`:
```
import com.radixdlt.client.core.RadixUniverse;

public class ChatBot {
    static {
        RadixUniverse.bootstrap(Bootstrap.ALPHANET);
    }
	
    public ChatBot() {
    }
}
```
This will initialize the connections to the network via the bootstrap nodes available on the **ALPHANET**.

# Create a Radix Identity
Next, we generate a `RadixIdentity` which will handle the private/public key logic on behalf of the chatbot. `chatbot.key` is the file where the private key will be saved and loaded.
```
import com.radixdlt.client.core.RadixUniverse;
import com.radixdlt.client.core.identity.RadixIdentity;
import com.radixdlt.client.core.identity.SimpleRadixIdentity;
import java.io.IOException;

public class ChatBot {
    static {
        RadixUniverse.bootstrap(Bootstrap.ALPHANET);
    }
	
    public ChatBot() throws IOException {
        // Load Identity
        final RadixIdentity chatBotIdentity = new SimpleRadixIdentity("chatbot.key");
    }
}
```

# Create a Radix Address
Next, using the public key of the identity we can generate a unique Radix address, which is your unique identifier in the Universe.

```
import com.radixdlt.client.core.RadixUniverse;
import com.radixdlt.client.core.address.RadixAddress;
import com.radixdlt.client.core.crypto.ECPublicKey;
import com.radixdlt.client.core.identity.RadixIdentity;
import com.radixdlt.client.core.identity.SimpleRadixIdentity;
import java.io.IOException;

public class ChatBot {
    static {
        RadixUniverse.bootstrap(Bootstrap.ALPHANET);
    }

    private final RadixAddress address;

    public ChatBot() throws IOException {
        // Load Identity
        final RadixIdentity chatBotIdentity = new SimpleRadixIdentity("chatbot.key");
        final ECPublicKey publicKey = chatBotIdentity.getPublicKey();
        this.address = RadixUniverse.getInstance().getAddressFrom(publicKey);
    }
}
```
Congratulations, you now have an address from which you are able to receive messages. We will do this in the next step.

# Receive messages
Now to recieve a message we will:
* Initialize Radix Messaging module
* Subscribe a listener to our address
* Decrypt each message (using our identity)
* Print to console every message we receive

```
import com.radixdlt.client.core.RadixUniverse;
import com.radixdlt.client.core.address.RadixAddress;
import com.radixdlt.client.core.crypto.ECPublicKey;
import com.radixdlt.client.core.identity.RadixIdentity;
import com.radixdlt.client.core.identity.SimpleRadixIdentity;
import com.radixdlt.client.core.observable.Observable;
import com.radixdlt.client.messaging.RadixMessage;
import com.radixdlt.client.messaging.RadixMessaging;
import java.io.IOException;

public class ChatBot {
    static {
        RadixUniverse.bootstrap(Bootstrap.ALPHANET);
    }

    private final RadixAddress address;

    public ChatBot() throws IOException {
        // Load Identity
        final RadixIdentity chatBotIdentity = new SimpleRadixIdentity("chatbot.key");
        final ECPublicKey publicKey = chatBotIdentity.getPublicKey();
        this.address = RadixUniverse.getInstance().getAddressFrom(publicKey);

        // Subscribe/Decrypt messages
        final Observable<RadixMessage> messageObservables = RadixMessaging.getInstance()
            .getAllMessagesDecrypted(chatBotIdentity);

        // Print messages
        messageObservables.subscribe(System.out::println);
    }
}
```

# Send messages
As a chatbot we will reply to any messages we are sent. We do this by:
* Subscribe another listener to our address
* Filter messages so we only reply to messages not sent us
* Create and send an encrypted echo message to the original sender

```
import com.radixdlt.client.core.RadixUniverse;
import com.radixdlt.client.core.address.RadixAddress;
import com.radixdlt.client.core.crypto.ECPublicKey;
import com.radixdlt.client.core.identity.RadixIdentity;
import com.radixdlt.client.core.identity.SimpleRadixIdentity;
import com.radixdlt.client.core.identity.OneTimeUseIdentity;
import com.radixdlt.client.core.observable.Observable;
import com.radixdlt.client.messaging.RadixMessage;
import com.radixdlt.client.messaging.RadixMessaging;
import java.io.IOException;
import java.util.function.Function;

public class ChatBot {
    static {
        RadixUniverse.bootstrap(Bootstrap.ALPHANET);
    }
	
    private final RadixAddress address;

    public ChatBot(Function<String,String> chatBotAlgorithm) {
        // Load Identity
        final RadixIdentity chatBotIdentity = new SimpleRadixIdentity("chatbot.key");
        final ECPublicKey publicKey = chatBotIdentity.getPublicKey();
        this.address = RadixUniverse.getInstance().getAddressFrom(publicKey);

        // Subscribe/Decrypt messages
        final Observable<RadixMessage> messageObservables = RadixMessaging.getInstance()
                                                                    .getAllMessagesDecrypted(chatBotIdentity);
		
        // Print messages
        messageObservables.subscribe(System.out::println);

        // Chatbot replies
        messageObservables
            .filter(message -> !message.getFrom().equals(address)) // Don't reply to ourselves!
            .filter(message -> Math.abs(message.getTimestamp() - System.currentTimeMillis()) < 60000) // Only reply to recent messages
            .subscribe(message ->
                RadixMessaging.getInstance()
                    .sendMessage(chatBotAlgorithm.apply(message.getContent()), chatBotIdentity, message.getFrom());
	}
}
```

# Finishing touches
To finish off, let's:
* Use a `Function<String,String>` to represent the Chatbot algorithm to make it easily extensible
* Construct a `main` method to run and test by sending a message to it's address

```
import com.radixdlt.client.core.Bootstrap;
import com.radixdlt.client.core.RadixUniverse;
import com.radixdlt.client.core.address.RadixAddress;
import com.radixdlt.client.core.crypto.ECPublicKey;
import com.radixdlt.client.core.identity.OneTimeUseIdentity;
import com.radixdlt.client.core.identity.RadixIdentity;
import com.radixdlt.client.core.identity.SimpleRadixIdentity;
import com.radixdlt.client.core.network.AtomSubmissionUpdate;
import com.radixdlt.client.messaging.RadixMessage;
import com.radixdlt.client.messaging.RadixMessaging;
import io.reactivex.Observable;
import io.reactivex.ObservableSource;
import java.util.function.Function;

public class ChatBot {
	static {
		RadixUniverse.bootstrap(Bootstrap.ALPHANET);
	}

	private final RadixAddress address;

	public ChatBot(Function<String,String> chatBotAlgorithm) throws Exception {
		// Load Identity
		final RadixIdentity chatBotIdentity = new SimpleRadixIdentity("chatbot.key");
		final ECPublicKey publicKey = chatBotIdentity.getPublicKey();
		this.address = RadixUniverse.getInstance().getAddressFrom(publicKey);

		// Subscribe/Decrypt messages
		final Observable<RadixMessage> messageObservables = RadixMessaging.getInstance()
			.getAllMessagesDecrypted(chatBotIdentity);

		// Print messages
		messageObservables.subscribe(System.out::println);

		// Chatbot replies
		messageObservables
			.filter(message -> !message.getFrom().equals(address)) // Don't reply to ourselves!
			.filter(message -> Math.abs(message.getTimestamp() - System.currentTimeMillis()) < 60000) // Only reply to recent messages
			.flatMap((io.reactivex.functions.Function<RadixMessage, ObservableSource<AtomSubmissionUpdate>>) message ->
				RadixMessaging.getInstance().sendMessage(chatBotAlgorithm.apply(message.getContent() + " from Bot!"), chatBotIdentity, message.getFrom())
			).subscribe(System.out::println, Throwable::printStackTrace);
	}

	public static void main(String[] args) throws Exception {
		ChatBot chatBot = new ChatBot(Function.identity());
		System.out.println("Chatbot address: " + chatBot.address);

		// Send message to bot
		RadixIdentity oneTimeUseIdentity = new OneTimeUseIdentity();
		RadixMessaging.getInstance()
			.sendMessage("Hello World", oneTimeUseIdentity, chatBot.address)
			.subscribe(System.out::println);
	}
}

```

Running this will produce output similar to this:
```
Chatbot address: JGX2vijpLPBqTbtbznT81MGM7vVSDNDT95xHuChVdHnGzk9vBie
JGePib7zXBWa4ExNkpCmMbfkNy8H6UP351gMsdoYMgsrGUC43aB -> JGX2vijpLPBqTbtbznT81MGM7vVSDNDT95xHuChVdHnGzk9vBie: Hello World
JGX2vijpLPBqTbtbznT81MGM7vVSDNDT95xHuChVdHnGzk9vBie -> JGePib7zXBWa4ExNkpCmMbfkNy8H6UP351gMsdoYMgsrGUC43aB: Hello World from Bot!
```

Congratulations! You have now created a ChatBot connected to the Radix Network.
