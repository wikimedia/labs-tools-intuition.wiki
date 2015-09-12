See <https://github.com/Krinkle/intuition/issues/45> for background information on this subject.

## Migration

To move messages to your own repo, follow these steps in below order.

First, make sure your project does not use any `/data/project/intuition` files on Tool Labs. Install Intuition into your project directly. See updated instructions in the [readme](https://github.com/Krinkle/intuition#readme).
 * You'll find that composer is not installed by default on the tools-login server. See [T104789](https://phabricator.wikimedia.org/T104789#1615175) for instructions.
 * For the time being, there's no need to register the domain as it is still part of the library. The switch to a local installation will ensure that in later steps (when we remove messages from the central install) your tool will continue to work with the local version.

Once your project is migrated and the update is deployed on Tool Labs, there's four steps:

1. Copy your messages directory from `intuition:/language/messages/:domain` to `your-repo:/messages`, commit, and push to your master branch on GitHub. (example: [Krinkle/mw-tool-orphantalk@d6986d07](https://github.com/Krinkle/mw-tool-orphantalk/commit/d6986d079cf73b4c7dfee7dad40a7d78e63b3186))
2. Register your new local text domain. (example: [Krinkle/mw-tool-orphantalk](https://github.com/Krinkle/mw-tool-orphantalk/blob/d6986d079cf73b4c7dfee7dad40a7d78e63b3186/public_html/index.php#L21))
3. Register your repo at translatewiki by sending a commit such as [wikimedia/translatewiki@bb2b523fb30](https://github.com/wikimedia/translatewiki/commit/bb2b523fb30) (<https://gerrit.wikimedia.org/r/237193>) to Gerrit for review.
4. Add @Nikerabbit and @siebrand as collaborators in your repository settings on GitHub.

That's it. Your project is now independent and will receive translatewiki.net updates directly. Make sure you [watch your repository](https://help.github.com/articles/watching-repositories/) and look for those translatewiki.net updates. Git pull on Tool Labs to deploy them.
