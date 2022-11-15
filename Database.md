-- phpMyAdmin SQL Dump
-- version 4.7.7
-- https://www.phpmyadmin.net/
--
-- Host: 187.45.196.223
-- Generation Time: Nov 15, 2022 at 07:24 PM
-- Server version: 5.7.32-35-log
-- PHP Version: 5.6.40-0+deb8u12

SET SQL_MODE = "NO_AUTO_VALUE_ON_ZERO";
SET AUTOCOMMIT = 0;
START TRANSACTION;
SET time_zone = "+00:00";


/*!40101 SET @OLD_CHARACTER_SET_CLIENT=@@CHARACTER_SET_CLIENT */;
/*!40101 SET @OLD_CHARACTER_SET_RESULTS=@@CHARACTER_SET_RESULTS */;
/*!40101 SET @OLD_COLLATION_CONNECTION=@@COLLATION_CONNECTION */;
/*!40101 SET NAMES utf8mb4 */;

--
-- Database: `onecart`
--

-- --------------------------------------------------------

--
-- Table structure for table `cathegory`
--

CREATE TABLE `cathegory` (
  `id` int(11) NOT NULL,
  `name` varchar(100) COLLATE latin1_general_ci NOT NULL,
  `status` int(11) NOT NULL DEFAULT '1'
) ENGINE=InnoDB DEFAULT CHARSET=latin1 COLLATE=latin1_general_ci COMMENT='Cathegory product';

--
-- Dumping data for table `cathegory`
--

INSERT INTO `cathegory` (`id`, `name`, `status`) VALUES
(5, 'Arroz', 1),
(6, 'Carnes e miudezas, comestíveis', 1),
(7, 'Cervejas, chopes, refrigerantes, águas e outras bebidas', 1);

-- --------------------------------------------------------

--
-- Table structure for table `groups`
--

CREATE TABLE `groups` (
  `id` mediumint(8) UNSIGNED NOT NULL,
  `name` varchar(20) NOT NULL,
  `description` varchar(100) NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Dumping data for table `groups`
--

INSERT INTO `groups` (`id`, `name`, `description`) VALUES
(1, 'admin', 'Administrator'),
(2, 'members', 'General User');

-- --------------------------------------------------------

--
-- Table structure for table `image`
--

CREATE TABLE `image` (
  `id` int(11) NOT NULL,
  `image` varchar(100) COLLATE latin1_general_ci DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1 COLLATE=latin1_general_ci;

-- --------------------------------------------------------

--
-- Table structure for table `shop_type`
--

CREATE TABLE `shop_type` (
  `id` int(11) NOT NULL,
  `description` varchar(50) COLLATE latin1_general_ci NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1 COLLATE=latin1_general_ci;

--
-- Dumping data for table `shop_type`
--

INSERT INTO `shop_type` (`id`, `description`) VALUES
(1, 'Supermercado'),
(2, 'Açougue'),
(3, 'Verdurão'),
(4, 'Cosméticos'),
(5, 'Hamburgeria'),
(6, 'Restaurante'),
(7, 'Distribuidora de Bebidas'),
(8, 'Loja de Ferragens'),
(9, 'Papelaria'),
(10, 'Eletrodomésticos'),
(11, 'Panificadora'),
(99, 'Outros');

-- --------------------------------------------------------

--
-- Table structure for table `table_name`
--

CREATE TABLE `table_name` (
  `id` int(11) NOT NULL,
  `image` int(11) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=latin1 COLLATE=latin1_general_ci;

-- --------------------------------------------------------

--
-- Table structure for table `template`
--

CREATE TABLE `template` (
  `id` int(11) NOT NULL,
  `description` varchar(200) CHARACTER SET utf16 NOT NULL,
  `header_image` varchar(100) CHARACTER SET utf16 DEFAULT NULL,
  `footer_image` varchar(100) CHARACTER SET utf16 DEFAULT NULL,
  `complete_image` varchar(100) CHARACTER SET utf16 DEFAULT NULL,
  `middle_image` varchar(100) DEFAULT NULL,
  `background_image` varchar(100) DEFAULT NULL,
  `logo` varchar(100) CHARACTER SET utf16 DEFAULT NULL,
  `footer_text` varchar(55) CHARACTER SET utf16 DEFAULT NULL,
  `header_left_text` varchar(28) CHARACTER SET utf16 DEFAULT NULL,
  `badge_image` varchar(50) DEFAULT NULL,
  `id_user` int(10) NOT NULL,
  `header_text_right` varchar(30) DEFAULT NULL,
  `footer_text2` varchar(78) DEFAULT NULL,
  `template_type` varchar(20) DEFAULT NULL COMMENT '** COMPLETE - A TEMPLATE IS FULL TEXT, \nIMAGE AND LOGO\n** PARTIAL - THE TEMPLATE HAS ',
  `has_logo` int(11) DEFAULT NULL COMMENT '0 - false\n1 - true',
  `has_left_text` int(11) DEFAULT NULL COMMENT '0 - false, 1 - true',
  `has_right_text` int(11) DEFAULT NULL COMMENT '0 - false, 1 - true',
  `has_footer_text` int(11) DEFAULT NULL COMMENT '0 - false, 1 - true',
  `main_color` varchar(20) DEFAULT '#FFFF00',
  `status` int(11) DEFAULT '1',
  `font_color` varchar(15) DEFAULT '#FFFFFF',
  `id_model` int(11) DEFAULT NULL,
  `id_model_type` int(11) DEFAULT NULL,
  `order_template` int(11) DEFAULT NULL,
  `type_template` int(11) DEFAULT NULL,
  `font_collor_product` varchar(10) DEFAULT NULL,
  `product_collor_with_background` varchar(10) DEFAULT NULL,
  `font_collor_bottom` varchar(10) DEFAULT NULL,
  `collor_form_bottom` varchar(10) DEFAULT NULL,
  `collor_form_font_bottom` varchar(10) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Dumping data for table `template`
--

INSERT INTO `template` (`id`, `description`, `header_image`, `footer_image`, `complete_image`, `middle_image`, `background_image`, `logo`, `footer_text`, `header_left_text`, `badge_image`, `id_user`, `header_text_right`, `footer_text2`, `template_type`, `has_logo`, `has_left_text`, `has_right_text`, `has_footer_text`, `main_color`, `status`, `font_color`, `id_model`, `id_model_type`, `order_template`, `type_template`, `font_collor_product`, `product_collor_with_background`, `font_collor_bottom`, `collor_form_bottom`, `collor_form_font_bottom`) VALUES
(1, 'Super ', '4_Ofertas_Azul_header.jpg', '4_Ofertas_Azul_Footer.png', '4_Ofertas_Azul_header.jpg', 'meio.png', NULL, NULL, '', NULL, NULL, 1, '', '', NULL, 0, 0, 0, 0, '#0D349E', 1, '#FFFFFF', NULL, NULL, 2, 1, '#000000', '', '#FFFFFF', '#000000', NULL),
(8, 'Super', '4_Ofertas_Azul_header.jpg', '4_Ofertas_Azul_Footer.png', '4_Ofertas_Azul_header.jpg', 'meio.png', NULL, NULL, '', NULL, NULL, 1, '', '', NULL, 0, 0, 0, 0, '#0D349E', 0, '#FFFFFF', NULL, NULL, 6, 1, '#000000', NULL, NULL, '#000000', NULL),
(9, 'Supermercado Vitoria', '5_Arte Vitoria Cabecalho.jpg', '5_ARTE VITORIA RODAPE.png', '5_Arte Vitoria Complete.jpg', 'meio.png', NULL, NULL, '', NULL, NULL, 2, NULL, NULL, NULL, 0, 1, 1, 1, '#ff0000', 1, '#FFFFFF', NULL, NULL, 6, 1, '#000000', NULL, NULL, '#000000', NULL);
-- --------------------------------------------------------

--
-- Table structure for table `users`
--

CREATE TABLE `users` (
  `id` int(11) UNSIGNED NOT NULL,
  `ip_address` varchar(45) NOT NULL,
  `username` varchar(100) DEFAULT NULL,
  `password` varchar(255) NOT NULL,
  `email` varchar(254) NOT NULL,
  `activation_selector` varchar(255) DEFAULT NULL,
  `activation_code` varchar(255) DEFAULT NULL,
  `forgotten_password_selector` varchar(255) DEFAULT NULL,
  `forgotten_password_code` varchar(255) DEFAULT NULL,
  `forgotten_password_time` int(11) UNSIGNED DEFAULT NULL,
  `remember_selector` varchar(255) DEFAULT NULL,
  `remember_code` varchar(255) DEFAULT NULL,
  `created_on` int(11) UNSIGNED NOT NULL,
  `last_login` int(11) UNSIGNED DEFAULT NULL,
  `active` tinyint(1) UNSIGNED DEFAULT NULL,
  `first_name` varchar(50) DEFAULT NULL,
  `last_name` varchar(50) DEFAULT NULL,
  `company` varchar(100) DEFAULT NULL,
  `phone` varchar(20) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Dumping data for table `users`
--

INSERT INTO `users` (`id`, `ip_address`, `username`, `password`, `email`, `activation_selector`, `activation_code`, `forgotten_password_selector`, `forgotten_password_code`, `forgotten_password_time`, `remember_selector`, `remember_code`, `created_on`, `last_login`, `active`, `first_name`, `last_name`, `company`, `phone`) VALUES
(275, '179.251.248.90', '', '$2y$10$v91sANmxBuOzMmUXHkKTvOQk1N9OZ.FJl1F.HJiQXNGbNgV9G2ppm', 'teste@gmail.com', NULL, NULL, NULL, NULL, NULL, NULL, NULL, 1667223081, 1668364887, 1, NULL, NULL, NULL, NULL);

-- --------------------------------------------------------

--
-- Table structure for table `users_groups`
--

CREATE TABLE `users_groups` (
  `id` int(11) UNSIGNED NOT NULL,
  `user_id` int(11) UNSIGNED NOT NULL,
  `group_id` mediumint(8) UNSIGNED NOT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Dumping data for table `users_groups`
--

INSERT INTO `users_groups` (`id`, `user_id`, `group_id`) VALUES

(275, 261, 2);

-- --------------------------------------------------------

--
-- Table structure for table `user_detail`
--

CREATE TABLE `user_detail` (
  `id` int(11) NOT NULL,
  `id_user` int(11) NOT NULL,
  `mobile_number` varchar(20) DEFAULT NULL,
  `address` varchar(100) DEFAULT NULL,
  `footer_text` varchar(55) DEFAULT NULL,
  `footer_text2` varchar(78) DEFAULT NULL,
  `image_link` varchar(50) DEFAULT NULL,
  `image_name_origin` varchar(50) DEFAULT NULL,
  `company_name` varchar(100) DEFAULT NULL,
  `city` varchar(50) NOT NULL,
  `shop_type` int(11) NOT NULL,
  `image_height` varchar(10) DEFAULT NULL,
  `image_width` varchar(10) DEFAULT NULL,
  `beta_tester` varchar(100) DEFAULT '0',
  `image_height_big` varchar(10) DEFAULT NULL,
  `image_width_big` varchar(10) DEFAULT NULL
) ENGINE=InnoDB DEFAULT CHARSET=utf8;

--
-- Dumping data for table `user_detail`
--

INSERT INTO `user_detail` (`id`, `id_user`, `mobile_number`, `address`, `footer_text`, `footer_text2`, `image_link`, `image_name_origin`, `company_name`, `city`, `shop_type`, `image_height`, `image_width`, `beta_tester`, `image_height_big`, `image_width_big`) VALUES
(256, 275, '61-996682868', NULL, 'Faça seu pedido pelo telefone: 61-996682868', NULL, '275_20221111-20-53-24.png', 'logo_meus_encartes.png', 'Supermercado Rezende', '', 1, '', '150', '0', NULL, NULL);

--
-- Indexes for dumped tables
--

--
-- Indexes for table `cathegory`
--
ALTER TABLE `cathegory`
  ADD PRIMARY KEY (`id`),
  ADD UNIQUE KEY `cathegory_id_uindex` (`id`);

--
-- Indexes for table `groups`
--
ALTER TABLE `groups`
  ADD PRIMARY KEY (`id`);

--
-- Indexes for table `image`
--
ALTER TABLE `image`
  ADD PRIMARY KEY (`id`),
  ADD KEY `image_image_index` (`image`);

--
-- Indexes for table `table_name`
--
ALTER TABLE `table_name`
  ADD PRIMARY KEY (`id`),
  ADD UNIQUE KEY `table_name_image_uindex` (`image`);

--
-- Indexes for table `template`
--
ALTER TABLE `template`
  ADD PRIMARY KEY (`id`),
  ADD KEY `template_id_user_IDX` (`id_user`,`status`,`type_template`) USING BTREE,
  ADD KEY `template_id_user_IDX_1` (`id_user`,`status`) USING BTREE;

--
-- Indexes for table `users`
--
ALTER TABLE `users`
  ADD PRIMARY KEY (`id`),
  ADD KEY `users_password_IDX` (`password`,`email`) USING BTREE;

--
-- Indexes for table `users_groups`
--
ALTER TABLE `users_groups`
  ADD PRIMARY KEY (`id`),
  ADD UNIQUE KEY `uc_users_groups` (`user_id`,`group_id`),
  ADD KEY `fk_users_groups_users1_idx` (`user_id`),
  ADD KEY `fk_users_groups_groups1_idx` (`group_id`);

--
-- Indexes for table `user_detail`
--
ALTER TABLE `user_detail`
  ADD PRIMARY KEY (`id`),
  ADD UNIQUE KEY `user_detail_id_user_uindex` (`id_user`);

--
-- AUTO_INCREMENT for dumped tables
--

--
-- AUTO_INCREMENT for table `groups`
--
ALTER TABLE `groups`
  MODIFY `id` mediumint(8) UNSIGNED NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=3;

--
-- AUTO_INCREMENT for table `image`
--
ALTER TABLE `image`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=112842;

--
-- AUTO_INCREMENT for table `table_name`
--
ALTER TABLE `table_name`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT;

--
-- AUTO_INCREMENT for table `template`
--
ALTER TABLE `template`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=107;

--
-- AUTO_INCREMENT for table `users`
--
ALTER TABLE `users`
  MODIFY `id` int(11) UNSIGNED NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=280;

--
-- AUTO_INCREMENT for table `users_groups`
--
ALTER TABLE `users_groups`
  MODIFY `id` int(11) UNSIGNED NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=294;

--
-- AUTO_INCREMENT for table `user_detail`
--
ALTER TABLE `user_detail`
  MODIFY `id` int(11) NOT NULL AUTO_INCREMENT, AUTO_INCREMENT=261;
COMMIT;

/*!40101 SET CHARACTER_SET_CLIENT=@OLD_CHARACTER_SET_CLIENT */;
/*!40101 SET CHARACTER_SET_RESULTS=@OLD_CHARACTER_SET_RESULTS */;
/*!40101 SET COLLATION_CONNECTION=@OLD_COLLATION_CONNECTION */;
