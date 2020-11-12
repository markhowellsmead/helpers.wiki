This solution uses the REST API to lazy-load posts on demand. The loading in this example takes place when a button is clicked.

## Javascript (jQuery for now)
```javascript
String.prototype.replaceAll = function (search, replacement) {
	var target = this;
	return target.replace(new RegExp(search, 'g'), replacement);
};

(function ($) {

	var $list,
		$button, $buttonWrapper,
		$api_link = null,
		api_root = null,
		card_template = '',
		pageIndex = 2;

	var appendPosts = function (posts, textStatus, jqXHR) {

		if(parseInt(jqXHR.getResponseHeader('X-WP-TotalPages')) === pageIndex) {
			$buttonWrapper.hide();
		} else {
			$button.removeAttr('disabled');
		}

		pageIndex++;
		var resultCards = '';

		$.each(posts, function () {
			resultCards += card_template.replaceAll('{{ data.id }}', this.id)
				.replaceAll('{{ data.date_c }}', this.date_c)
				.replaceAll('{{ permalink }}', this.link)
				.replaceAll('{{ title }}', this.title.rendered)
				.replaceAll('{{ excerpt }}', this.excerpt && this.excerpt.rendered ? '<div class="c-cardlist__excerpt">' + this.excerpt.rendered + '</div>' : '')
				.replaceAll('{{ thumbnail }}', this.cardlist_image !== '' ? this.cardlist_image : '<div class="c-cardlist__figure c-cardlist__figure--empty"></div>')
				.replaceAll('{{ author_text }}', this.author_text);
		});

		$list.append($(resultCards));

		if($list.data('masonry')) {
			$list.isotope('appended', $resultCards);
			$list.isotope('layout');
			$list.imagesLoaded().progress(function () {
				$list.isotope('layout');
			});
		}

		$(window).trigger('ct::updateequalizer');

	};

	$(document).ready(function () {
		$api_link = $('link[rel="https://api.w.org/"]');
		api_root = $api_link.attr('href');

		card_template = $('[data-post-template]').html();
		$list = $('[data-lazyload-posts]');
		$buttonWrapper = $('[data-load-posts-wrapper]');
		$button = $('[data-load-posts]');
		per_page = $button.data('load-posts');

		if(parseInt($list.data('lazyload-total-posts')) <= parseInt($list.data('lazyload-per-page'))) {
			$button.hide();
		} else {

			$button.on('click.loadposts', function () {

				$(this).blur();
				$(this).attr('disabled', 'disabled');

				var requestData = {
					_embed: true,
					page: pageIndex,
					per_page: per_page,
					lang: $('html').attr('lang').substring(0, 2)
				};

				switch ($list.data('lazyload-termtype')) {
				case 'tag':
					requestData.tags = parseInt($list.data('lazyload-term'));
					break;
				case 'category':
					requestData.categories = parseInt($list.data('lazyload-term'));
					break;
				}

				if(parseInt($list.data('lazyload-per-page'))) {
					requestData.per_page = parseInt($list.data('lazyload-per-page'));
				}

				$.ajax({
					type: "GET",
					dataType: "json",
					url: api_root + 'wp/v2/posts',
					data: requestData,
					success: function (data, textStatus, jqXHR) {
						appendPosts(data, textStatus, jqXHR);
					}
				});
			});
		}

	});

})(jQuery);
```
