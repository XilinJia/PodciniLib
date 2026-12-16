# PodciniLib

Contains API's and common routines for developing extensions for Podcini.A

## How to use:

Add it in your root settings.gradle at the end of repositories:

	dependencyResolutionManagement {
		repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
		repositories {
			mavenCentral()
			maven { url 'https://jitpack.io' }
		}
	}
	
In build.gradle:
	
	dependencies {
		implementation 'com.github.XilinJia:PodciniLib:Tag'
	}
	
### To develop a source server app:

implement API:

	interface IPodciniGateway {
		@nullable ProviderAttrs getAttributes();
		@nullable IFeedSearchProvider getSearchProvider();
		@nullable IMediaSearchProvider getMediaSearcher();
		@nullable Provider getProvider();
	}

	class XXXGateway: IPodciniGateway.Stub()

	interface Provider {
		HTTPAttribs httpAtribsFor(in String url);
		int canHandleUrl(in String url);
		@nullable EpisodeIPC buildEpisode(in String url);
		List<ChapterIPC> getChapters(in String url);
		@nullable String getEpisodeDescription(in String url);
		List<CaptionSpec> getCaptionSpecs(in String url);
		MediaSpecs getMediaSpecs(in String url, in List<String> preferredLocales, in boolean force);
		List<String> feedsTitlesAtUrl(in String url_);
		@nullable FeedIPC buildFeed(in String url, int index);
		@nullable FeedIPC feedToUpdate(in String url);
		List<EpisodeIPC> getEpisodes(in int total, in long since);
	}	
	
	class XXXProvider: Provider.Stub() { ... }
	
And optionally:

	interface IFeedSearchProvider {
		String getName();
		boolean urlNeedsLookup(String url);
		List<FeedSearchResult> search(String query);
		String lookupUrl(String url);
	}
	
	class XXXSearcher : IFeedSearchProvider.Stub() { ... }
	
	interface IMediaSearchProvider {
		String getName();
		List<EpisodeIPC> searchQuick(String query);
		List<EpisodeIPC> search(String query, int limit);
		List<EpisodeIPC> getMoreItems();
	}

	class YYYSearcher : IMediaSearchProvider.Stub() { ... }

When ready to connect with Podcini.A, register at https://github.com/XilinJia/Podcini.A with a feedType string and a brief description of the app.
